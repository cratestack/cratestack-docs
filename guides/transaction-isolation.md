---
title: Transaction Isolation
description: Explicit isolation levels and retry-on-serialization-failure semantics through `run_in_isolated_tx`, the `@isolation` procedure attribute (enforced since 0.14.1; ignored through 0.14.0), and, unreleased on main, advisory locks, row-locking reads (`.lock(Lock::..)`), `claim()`, the database clock (`tx.now()`), `db.transaction_with(TxOptions)`, `tx.savepoint(..)`, `db.transaction_with_retry(..)` and `tx.set_local(..)`.
---

# Transaction Isolation

Banking flows that read state and write back based on that state — money
movement, hold consumption, settlement — need stronger semantics than the
PostgreSQL default of `READ COMMITTED`. CrateStack exposes the two pieces
this requires: explicit per-transaction isolation levels and a retry
loop for serialization failures. `run_in_isolated_tx` is the hand-rolled
form for code that owns a pool, and works in every release. The
[`@isolation`](#procedure-level-isolation) procedure attribute does the
same from the schema since 0.14.1: through 0.14.0 it
is ignored.

## `run_in_isolated_tx`

The helper wraps a closure in `BEGIN`, `SET TRANSACTION ISOLATION LEVEL ...`,
the closure body, and `COMMIT`:

```rust
use cratestack::{cratestack_error_from_sqlx, run_in_isolated_tx, TransactionIsolation, CratestackError};

run_in_isolated_tx(
    &pool,
    TransactionIsolation::Serializable,
    |mut tx| async move {
        let (balance,): (i64,) = sqlx::query_as("SELECT balance FROM accounts WHERE id = $1")
            .bind(account_id)
            .fetch_one(&mut *tx)
            .await
            .map_err(cratestack_error_from_sqlx)?;
        if balance < amount {
            return Err(CratestackError::Validation("insufficient funds".to_owned()));
        }
        sqlx::query("UPDATE accounts SET balance = balance - $1 WHERE id = $2")
            .bind(amount)
            .bind(account_id)
            .execute(&mut *tx)
            .await
            .map_err(cratestack_error_from_sqlx)?;
        Ok(((), tx))
    },
)
.await?;
```

Use `cratestack_error_from_sqlx` rather than `|e| CratestackError::Database(e.to_string())`
at sqlx call sites — it preserves the SQLSTATE code and constraint name on
the typed `CratestackError::DatabaseTyped` variant, so unique-violation helpers
and similar predicates can compare typed fields instead of substring-matching
the stringified detail. A missing row (`sqlx::Error::RowNotFound`) is mapped
to `CratestackError::NotFound` so the response is a 404 rather than a 500.

### Reading a database error

*(since 0.21.0, unreleased, [a24-context#745](https://github.com/skyengpro/a24-context/issues/745), [cratestack#1429](https://github.com/cratestack/cratestack/pull/1429))*
A `DatabaseTyped` (or `ConflictTyped`) error now carries the table, column and schema the
database named, next to the SQLSTATE and constraint. Read all of them through accessors on
`CratestackError`, so you never match the variant or the message text:

| Accessor | Returns |
| --- | --- |
| `db_sqlstate()` | the five-character SQLSTATE (`"23505"`) |
| `db_constraint()` | the constraint name, when the error is constraint-related |
| `db_table()` / `db_column()` / `db_schema()` | the table, column (NOT NULL and similar) and schema the server reported |
| `db_message()` | the server's own message text, for when you want it on purpose |

Each returns `None` for any other variant, including the untyped `Database(String)`.

**Log the accessors, not `Display`.** On 0.23.1 and earlier, `Display` prints the server
message, which can quote row values. The SQLSTATE, constraint, table, column and schema are
names from your schema, not row data, so they are the log-safe path. On those releases
`db_message()` is the same text `Display` prints, so keep it out of logs that must not carry
row values.

*(unreleased on main, [cratestack#1515](https://github.com/cratestack/cratestack/pull/1515))*
`Display` and `Debug` of a `DatabaseTyped` error (and of `DbErrorInfo`) no longer print the
driver message, because it can quote row values or, for a connection error, carry a URL and
password. `Display` is now `database: sqlstate 23505, constraint k, table t` (only the parts
the server named, or `database: error` when it named none), and `Debug` shows `detail` as
`<redacted>`. The message is reachable only on purpose, through `db_message()`, `detail()` or
the public `DbErrorInfo::detail` field. This is a behaviour change to log text only: a test
or alert that matches the old `Display` text must read `db_message()` instead. The wire
message is unchanged, and so is `ConflictTyped`, whose message is the public 409 message.
SQLite reports no table, so `db_table()` is `None` there.

A classification sketch (SQLSTATE plus constraint plus table, never the message):

```rust
match (err.db_sqlstate(), err.db_constraint(), err.db_table()) {
    // Unique violation on a named constraint: a conflict the caller can fix.
    (Some("23505"), Some(name), _) => handle_conflict(name),
    // Your own trigger's `RAISE ... USING ERRCODE = 'A2401'`: any code passes through.
    (Some("A2401"), _, _) => handle_reservation_refused(),
    // Serialization failure or deadlock: retry the transaction.
    (Some("40001" | "40P01"), _, _) => retry(),
    // A CHECK failure with a table and no constraint: no partition accepts the row.
    (Some("23514"), None, Some(table)) => handle_partition_miss(table),
    _ => fail(),
}
```

`DbErrorInfo`, the payload of both variants, is `#[non_exhaustive]` since 0.21.0, so a struct
literal outside `cratestack-core` no longer compiles. Build one with
`DbErrorInfo::new(detail).with_sqlstate(..).with_constraint(..).with_table(..).with_column(..).with_schema(..)`
and read it with its `table()`, `column()` and `schema()` methods (its `detail`, `sqlstate` and
`constraint` fields stay public).

Two more changes in 0.21.0 *(unreleased)*:

- sqlx `Configuration` and `Tls` errors map to the fixed messages `database connection
  configuration error` and `database TLS error` (still `Database`, not retryable). sqlx's own text
  for them can carry the connection URL and password, so the cause goes to tracing only.
- The migration runner, the idempotency store, the audit-table bootstrap and the materialized-view
  refresh used to flatten sqlx errors to `Database(String)`. They now go through
  `cratestack_error_from_sqlx`, so they keep their SQLSTATE and constraint, a lost connection
  there is `Unavailable` (503) instead of 500, and a missing row is `NotFound`.

The closure receives the transaction and must return it back paired with
the body's result — the wrapper owns the commit so the retry loop can
control it.

## Supported isolation levels

```rust
pub enum TransactionIsolation {
    ReadCommitted,
    RepeatableRead,
    Serializable,
}
```

Banks running money-movement code path use `Serializable`. Lighter
"consistent snapshot" reads use `RepeatableRead`. The default level
(without the helper) remains PG's `READ COMMITTED`.

## Retry on serialization failure

Under `Serializable` (SSI), Postgres can refuse to commit a transaction
that participates in a read-write dependency cycle, raising SQLSTATE
`40001`. Deadlock detection raises `40P01`. Both are transient: the
[PG docs are explicit](https://www.postgresql.org/docs/16/transaction-iso.html)
that the entire transaction must be retried.

The wrapper retries automatically:

1. up to 3 times via `run_in_isolated_tx`
2. up to a caller-chosen budget via `run_in_isolated_tx_with_retries(pool, level, retries, body)`
3. when a statement inside the body fails with `40001` or `40P01`
4. when `tx.commit()` itself fails with one of them: SSI can defer the conflict to commit time (write-skew)

Since 0.14.1, every other error is returned on the first attempt; in 0.14.0 and
earlier the helper also retried errors whose *text* looked like one of these (see below). After exhausting
retries, the last error is returned as is. For a `40001` mapped with
`cratestack_error_from_sqlx` that is a `DatabaseTyped` error, which a
handler answers as 500 `DATABASE_ERROR`, not the `409 TRANSACTION_ABORTED`
that [`@isolation`](#procedure-level-isolation) answers with. Banks running
heavily contended workloads tune the retry budget up; CAS-style
fast-fail flows tune it down to 1.

**Only database errors are retried** *(since 0.14.1)*. A typed
database error (`DatabaseTyped`, as `cratestack_error_from_sqlx` builds
it) is retried if and only if its SQLSTATE is `40001` or `40P01`; its
message is never read. Only the untyped `CratestackError::Database(String)`,
which has no SQLSTATE, is still classified by its text. In 0.14.0 and
earlier the helper also retried any error, `Validation` and `Internal`
included, whose text contained `40001`, `40P01`, `could not serialize
access` or `deadlock detected`. A body that echoed request data into its
own error (`field 'memo' length 40001 exceeds maximum 100`, or a
`RAISE EXCEPTION` with the requested amount) therefore ran again, with
anything it did outside the transaction, and the caller got the last
attempt's error instead of the first. This changes code that never uses
`@isolation`.

## Body must use the supplied transaction

Every statement in the body should run through `&mut *tx`. Statements
that escape to the pool will not see the snapshot the wrapper opened, and
won't roll back on retry. The closure signature pins this:

```rust
FnMut(Transaction<'static, Postgres>) -> impl Future<
    Output = Result<(T, Transaction<'static, Postgres>), CratestackError>,
>
```

The transaction goes in, the value plus the same transaction comes out.
It's `FnMut`, not `Fn` — the retry loop calls the closure again on each
serialization-failure retry, so it must be callable more than once.

*(Since 0.15.0, [cratestack#1117](https://github.com/cratestack/cratestack/issues/1117).)* The
framework's own reads for a write the body makes through `run_in_tx(&mut tx, ctx)` (create policies
with their relation lookups, the `@version` probe, the upsert update-policy check, the `@@audit`
bootstrap) run on that same transaction. They see the body's earlier writes, read its snapshot under
`REPEATABLE READ` and `SERIALIZABLE`, and take no second pooled connection. Through 0.14.2 only an
`@isolation` procedure read them on its transaction; every other caller read them on the pool.

## When commit-time retry matters

Two scenarios surface 40001 from `tx.commit()` rather than from a
statement:

1. **Write-skew anomaly.** Two transactions read overlapping rows, write
   disjoint rows, and SSI detects the read-write dependency only at the
   commit boundary.
2. **Predicate-lock contention.** A long-running SELECT participates in
   conflicts that aren't visible until the transaction tries to land.

The retry loop catches both, in `run_in_isolated_tx` and (since 0.14.1) in `@isolation`
dispatch. Without commit-time retry, callers would observe a transient
40001 despite the API advertising automatic retries.

## Procedure-level isolation

::: warning
**Since 0.14.1.** Enforcement of `@isolation` shipped in 0.14.1
([GHSA-r67q-4qqq-g9gm](https://github.com/cratestack/cratestack/blob/main/CHANGELOG.md),
see the `## 0.14.1` section of the framework CHANGELOG). **In every release from 0.2.0 through
0.14.0 the attribute is validated and then ignored:** the procedure runs on the pool at the server
default, normally `READ COMMITTED`, on REST, RPC (including `/rpc/batch`) and MCP. Two concurrent
declared-serializable withdrawals of 100 from a balance of 100 both succeeded. Earlier versions of
this page said a macro recorded the level for the handler to read; no such metadata ever existed.
On 0.14.0 and earlier, wrap the body yourself in `run_in_isolated_tx(db.pool(), ..)` and run its
SQL, and the write builders' `run_in_tx(&mut tx, ctx)`, through that transaction.
:::

Procedures declare their required isolation level inline:

```cstack
mutation procedure transferFunds(input: TransferInput): TransferResult
  @isolation("serializable")
  @allow(auth() != null)
```

Constraints enforced at parse time:

1. one `@isolation` attribute per procedure
2. the level argument is a quoted string: `"serializable"`, `"repeatable_read"`, or `"read_committed"`
   (case-insensitive; `"repeatable read"` with a space is accepted too)
3. *(since 0.14.1)* not on a `@stream` procedure: a streamed response is produced after the
   procedure returns, so there is no point at which to commit, and a partly sent stream cannot be
   retried
4. *(since 0.14.1)* not in a `datasource { provider = "none" }` schema; and
   `include_server_schema!(.., db = None)` refuses it with a compile error

The embedded role generates no procedures, and the client role only calls them, so neither is
affected.

### What the attribute does

A procedure that declares `@isolation(level)` runs, on every path that can execute it, inside one
transaction begun with `BEGIN ISOLATION LEVEL <level>`: REST (`/$procs/<name>`), RPC
(`/rpc/procedure.<name>`), `/rpc/batch`, MCP `tools/call`, and the generated
`<procedure>::invoke_with_db`. Inside that transaction run:

1. its authorization: `@allow` / `@deny` and any `@authorize(...)` check
2. its body
3. the policy checks of every write it makes (create policies with their relation lookups, the
   `@version` probe, upsert update-policy checks)
4. the [`@computed`](./computed-fields) fields of its output

On SQLSTATE `40001` or `40P01`, from a statement or from `COMMIT`, the attempt is rolled back and
run again from authorization onwards. The budget is 3 retries (4 attempts), with a short jittered
backoff between them, and no transaction is held while waiting. Change it per runtime:

```rust
let db = cratestack_schema::Cratestack::builder(pool)
    .with_isolation_max_retries(5) // 0 disables retry
    .build();
```

An attempt in which any operation saw a retriable error is retried even if the body caught that
error and returned `Ok`. The same classifier as the helper applies: only database errors are
retried, and a typed SQLSTATE is authoritative, so an application error or a `RAISE EXCEPTION`
whose message contains `40001` is returned once, as itself.

### The handle: `IsolatedCratestack`

The `ProcedureRegistry` method of an `@isolation` procedure takes
`db: &cratestack_schema::IsolatedCratestack` instead of `&Cratestack`. Every operation reachable
from it runs inside the procedure's transaction:

| Method | Behaviour |
| --- | --- |
| model accessors (`db.account()` …) | the usual delegates; each operation runs in a savepoint of the transaction, so a caught failure (a unique violation, say) does not abort the whole transaction |
| `bind_context` / `bind_auth` | the usual bound handle, over the same transaction |
| `transaction(async \|tx\| ..)` | a savepoint inside the transaction; `tx` is the raw-SQL door (`&mut ***tx`), and `run_in_tx(tx, ctx)` works inside it |
| `dispatch_audit_sink(events)` | queued, and dispatched once after the transaction commits |

It has no `pool()`, `events()`, `views()` or `queries()`: those run on the pool, so their absence
is a compile error rather than a silent escape from the transaction. Operations on the handle run
one at a time: a concurrent call (`tokio::join!` of two operations) or a re-entrant one (a
`.run(ctx)` inside `db.transaction(..)`, where `tx` already holds the connection) fails with
`INTERNAL_ERROR` instead of deadlocking. Inside `db.transaction`, use `run_in_tx(tx, ctx)`.

For this schema fragment (alongside your `datasource` and `auth` blocks):

```cstack
model Account {
  id Int @id
  balance Int

  @@allow("read", auth() != null)
  @@allow("update", auth() != null)
}

type Withdrawal {
  accountId Int
  amount Int
}

type Receipt {
  before Int
  after Int
}

mutation procedure withdraw(args: Withdrawal): Receipt
  @isolation("serializable")
  @allow(auth() != null)
```

the read, the check and the debit below form one `SERIALIZABLE` transaction, so two concurrent
withdrawals cannot both pass the balance check:

```rust
use cratestack_schema::procedures as p;

impl p::ProcedureRegistry for Procedures {
    async fn withdraw(
        &self,
        db: &cratestack_schema::IsolatedCratestack,
        ctx: &CratestackContext,
        args: p::withdraw::Args,
        _authorized: p::withdraw::Authorized,
    ) -> Result<p::withdraw::Output, CratestackError> {
        let id = args.args.accountId;
        let amount = args.args.amount;
        let account = db
            .account()
            .find_unique(id)
            .run(ctx)
            .await?
            .ok_or_else(|| CratestackError::NotFound("no account".into()))?;
        if account.balance < amount {
            return Err(CratestackError::Validation("insufficient funds".into()));
        }
        let updated = db
            .account()
            .update(id)
            .set(cratestack_schema::UpdateAccountInput {
                balance: Some(account.balance - amount),
            })
            .run(ctx)
            .await?;
        Ok(cratestack_schema::Receipt {
            before: account.balance,
            after: updated.balance,
        })
    }
}
```

A raw-SQL `db.transaction(..)` that leaves the transaction aborted (a failed statement whose error
the closure does not return) or ends it, or that is cancelled or panics before it finishes, fails
the whole attempt with `INTERNAL_ERROR` even if the body then returns `Ok`. Never issue `COMMIT`,
`ROLLBACK` or `END` through `tx`: what ran before a raw `COMMIT` stays committed, and if the same
attempt had also swallowed a serialization failure it is retried rather than failed, so that
work is committed again.

### Retries exhausted

When the retries run out, the response is **`409` with code `TRANSACTION_ABORTED`** (RPC code
`aborted`), and the fixed message `transaction could not be completed because of concurrent
updates; retry the request`. It is not `CONFLICT`: nothing was committed, and sending the same
request again is expected to succeed. `CratestackError::TransactionAborted` is the new error
variant. Every generated client knows the code: the TypeScript and Dart RPC runtimes list it, the
Rust client maps a batch frame's `aborted` to 409, and so does `@cratestack/link-batch`.

**The idempotency key is released.** `IdempotencyLayer` (REST and RPC) and MCP's idempotency
admission do not record this response: the reservation is released so the same `Idempotency-Key`
runs the call again. Every other response, errors included, is recorded as before.

**Only the procedure whose own retries ran out answers `TRANSACTION_ABORTED`.** An abort that
reaches a response any other way is answered as `500 INTERNAL_ERROR` (RPC `internal`), recorded
under the key, with the original SQLSTATE in the operator's log. That covers a procedure, with or
without `@isolation`, that calls another one and propagates its abort, a `@computed` resolver that
does, and a hand-written handler that returns the error of an `@isolation` procedure's
`invoke_with_db`. Such a caller may have committed work of its own before the abort, so telling
its client "nothing was committed, retry" could apply that work twice. Serve the procedure through
the generated router, or map the error yourself, to answer it as retryable.

### Side effects and retries

| Effect | On a retried or failed attempt |
| --- | --- |
| model writes, `@@audit` rows, `@@emit` outbox rows | rolled back with the attempt |
| `AuditSink` fan-out, outbox drain | deferred; performed once, after the attempt that commits |
| `@computed` output fields | resolved again with the attempt; a resolver error fails it |
| idempotency reservation, rate-limit admission | once per request; retries are invisible to them |
| anything the body does outside the database (HTTP calls, e-mail, a counter in `self`) | **repeated** |

The body, and the `@computed` resolvers of its output, must be safe to run more than once. Make
external effects idempotent or move them behind `@@emit`.

Resolvers of an `@isolation` procedure's output receive the same `&Cratestack` argument as before,
but bound to the attempt: their model reads see the body's writes. Their `pool()`, `views()`,
`queries()` and `events()` still run on the pool, outside the snapshot.

An `@isolation` procedure invoked from inside another's attempt (a resolver can do this with the
attempt-bound `&Cratestack` it receives) **joins** that transaction as a savepoint: it commits
nothing on its own and is not retried separately, since the outermost attempt owns the retries. It
is refused if it declares a stricter level than the attempt it would join. Joined calls run one at
a time; starting a second one while another is still running, or cancelling one half-way, fails
the whole attempt.

`@isolation` does not make an RPC batch atomic: each `/rpc/batch` frame is its own transaction, as
it was before.

### Upgrading

1. Find the procedures that declare it: `grep -rn '@isolation'` over your `.cstack` files.
2. Review each body, and the `@computed` resolvers of its output, for effects that must not repeat.
3. Change `db: &Cratestack` to `db: &IsolatedCratestack` in those methods. Replace `db.pool()`
   with `db.transaction(..)`, and remove any hand-written `run_in_isolated_tx(db.pool(), ..)`
   wrapper: the dispatch provides it now.
4. A hand-written caller of `<procedure>::invoke_with_db` passes
   `FnOnce(IsolatedCratestack, Authorized) -> Fut + Clone` instead of `FnOnce(Authorized) -> Fut`;
   it is called once per attempt.
5. Treat `409 TRANSACTION_ABORTED` (RPC `aborted`) as retryable, with the same `Idempotency-Key`.
   `409 CONFLICT` keeps its meaning.
6. Size the pool: each in-flight call holds one connection for its whole transaction.

Two further changes reach code without `@isolation`: the helper's retry classifier (above), and a
Postgres error from the framework's own reads (`find_unique`, `find_many`, projections,
aggregates), the `@authorize` probe, create-policy relation lookups and `@@audit` writes is now the
typed `DatabaseTyped` rather than `Database`, with the same code, status and message. Code that
matched `Database(_)` for those errors must also match `DatabaseTyped(_)`, or use `code()` /
`db_sqlstate()`.

The full design, including what stays outside the guarantee, is
[`docs/design/procedure-isolation.md`](https://github.com/cratestack/cratestack/blob/main/docs/design/procedure-isolation.md).

## Advisory locks inside a transaction

*(unreleased on main, [cratestack#1516](https://github.com/cratestack/cratestack/pull/1516); Postgres only)*
The `tx` that `db.transaction(async |tx| ..)` hands the body can take a Postgres advisory lock
on **that transaction's own connection**. A lock taken through a pooled builder would run on
some other connection and be released before the statement returned; these are released only
by the `COMMIT` or `ROLLBACK` of the transaction that took them. There is no unlock and no
session-level lock, so a pooled connection can never carry a lock back to the pool.

| Call | Behaviour |
| --- | --- |
| `tx.advisory_xact_lock(key).await?` | `pg_advisory_xact_lock`: waits, with no timeout of its own, until every other holder commits or rolls back |
| `tx.try_advisory_xact_lock(key).await? -> bool` | `pg_try_advisory_xact_lock`: never waits; `true` if this transaction now holds the key (including when it already did), `false` if another holds it |
| `tx.advisory_key(text, seed).await? -> AdvisoryKey` | the value of `hashtextextended(text, seed)`, computed by the database (one round trip, Postgres 11 or newer), so it always equals the same call in your SQL or a trigger |

`key` is anything `Into<AdvisoryKey>`: an `i64` (one `bigint` key) or an `(i32, i32)` pair.
`AdvisoryKey` is exported from `cratestack` and `cratestack_sqlx`.

```rust
db.transaction(async |tx| {
    let key = tx.advisory_key(&format!("transfer:{account_id}"), 0).await?;
    tx.advisory_xact_lock(key).await?;
    // read, decide, write: no other transaction holding this key is in here
    Ok::<_, CratestackError>(())
})
.await?;
```

The two key forms are different key spaces in Postgres: `Pair(1, 2)` never conflicts with
any `Single(_)`. A lock and the SQL that must agree with it have to use the same form.

Lock ordering is yours to get right:

- Take every lock the transaction needs **before its first write**, and in one global order
  (sort by key, or fix an order per kind), as you would for `SELECT .. FOR UPDATE` on
  several rows. Postgres aborts one victim of an advisory deadlock (`40P01`) but cannot tell
  you the order was wrong.
- Advisory locks are **not** ordered against row locks. A transaction that holds a row lock
  and then waits on an advisory key can deadlock with one that does the reverse. Pick one
  order (advisory first) and keep to it, triggers included.
- Prefer `try_advisory_xact_lock` when "someone else is already doing this" is an acceptable
  answer: it cannot deadlock. Bound a blocking wait with `TxOptions::lock_timeout` (see
  [Transaction options](#transaction-options)) or `SET LOCAL lock_timeout`.
- The key space is one flat, database-wide namespace shared with every other user of
  advisory locks, your triggers and other libraries included. Derive keys with
  `advisory_key` from a namespaced string rather than hand-picking small integers.
- Re-locking a key the transaction already holds succeeds at once.
- Inside an [`@isolation` procedure](#procedure-level-isolation), `db.transaction` is a
  `SAVEPOINT` of the procedure's transaction, so a lock lives until the outer transaction
  ends (or until the savepoint is rolled back, for a lock taken inside it).
- An `Err` from these calls, a deadlock victim included, leaves the transaction aborted:
  return it from the body so `db.transaction` rolls back.

SQLite has no `Tx` handle and no advisory locks (its write transactions are already
serialised), so these methods do not exist there: a compile error, not a silent no-op. They
have no schema, REST, RPC or client surface.

## Row locks on a read

*(unreleased on main, [cratestack#1530](https://github.com/cratestack/cratestack/pull/1530), closes [#1418](https://github.com/cratestack/cratestack/issues/1418); Postgres only)*
`find_unique(..)` and `find_many()` take a row lock, so two writers of one row can be serialised
without raw SQL. The lock modes are the Postgres ones, in the `Lock` enum exported from
`cratestack`:

| Call | SQL | Blocks |
| --- | --- | --- |
| `.lock(Lock::Update)` | `FOR UPDATE` | every other lock mode (what a `DELETE` or a key-column `UPDATE` takes) |
| `.lock(Lock::NoKeyUpdate)` | `FOR NO KEY UPDATE` | other writers; not `KeyShare`, so foreign-key checks against the row still go through |
| `.lock(Lock::Share)` | `FOR SHARE` | every writer of the row; other `Share` and `KeyShare` readers are allowed |
| `.lock(Lock::KeyShare)` | `FOR KEY SHARE` | only `Update` (a delete or a key change) |
| `.for_update()` | `FOR UPDATE` | the same as `.lock(Lock::Update)`, kept as it was |

`.nowait()` and `.skip_locked()` choose what happens when another transaction already holds the
row: `.nowait()` fails at once with SQLSTATE `55P03`, `.skip_locked()` leaves the locked row out
of the result. They are a last-one-wins pair (Postgres rejects both together). The builders that
take them are `find_unique` and `find_many`, in their plain, `.select(..)` and `.include(..)`
forms, on both the plain and the `.bind(ctx)` delegates.

```rust
use cratestack::Lock;

db.transaction(async |tx| {
    let account = db
        .account()
        .find_unique(account_id)
        .lock(Lock::NoKeyUpdate)
        .run_in_tx(tx, &ctx)
        .await?
        .ok_or(CratestackError::NotFound("account".to_owned()))?;
    // no other transaction can update or delete this row until this one ends
    db.account()
        .update(account_id)
        .set(UpdateAccountInput { balance: Some(account.balance - amount), ..Default::default() })
        .run_in_tx(tx, &ctx)
        .await?;
    Ok::<_, CratestackError>(())
})
.await?;
```

Things that bite:

- **A locked read needs a transaction.** A row lock lives until the transaction that took it
  commits or rolls back. `.lock(..).run(ctx)` (or `.for_update().run(ctx)`) on the bare pool
  returns `CratestackError::BadRequest`, because the lock would end with the statement. Use
  `run_in_tx(tx, ctx)` inside `db.transaction(..)`; inside an
  [`@isolation` procedure](#procedure-level-isolation) `.run(ctx)` already runs on the
  procedure's transaction, so it is allowed there. `.nowait()` or `.skip_locked()` without
  `.lock(..)` is refused the same way, on every path. It is a runtime error, not a compile
  error: the builders are shared with the unlocked read.
- **Behaviour change.** Before #1530, `.for_update().run(ctx)` on the pool ran, unlocked and
  uselessly. It now returns `BadRequest`; move it into `db.transaction(..)`.
- **The read policy applies in the same statement.** Only rows the caller may read (and that
  are not soft-deleted) are locked, and the filter is part of the locking statement, so
  Postgres re-checks it after waiting for a lock.
- **Only the model's own rows are locked**: not the rows a relation filter reads, and not the
  side-loaded relation of `.include(..)` (only the parent rows are locked).
- Keep the locked section short, take locks in one order, and take them before the first
  write. Row locks and [advisory locks](#advisory-locks-inside-a-transaction) are not ordered
  against each other either.
- SQLite has no row locks (its write transaction already locks the whole database), so
  `.lock(..)` does not exist on the embedded delegates: a compile error, not a silent no-op.
  There is no schema, REST, RPC or client surface.

## Claiming a batch: `claim()`

*(unreleased on main, [cratestack#1531](https://github.com/cratestack/cratestack/pull/1531), closes [#1441](https://github.com/cratestack/cratestack/issues/1441); Postgres only)*
A job, notification or webhook queue that reads rows with a lock and then updates them takes two
statements, so two workers can pick the same row between them, or one waits on the other's locks.
`db.<model>().claim()` (and `.bind(ctx).claim()`) is one statement that never waits on a held
row:

```sql
UPDATE t SET .. WHERE pk IN (
  SELECT pk FROM t WHERE <filters> AND <update policy>
  ORDER BY .. LIMIT n FOR UPDATE SKIP LOCKED
) RETURNING ..
```

```rust
let batch = db
    .job()
    .claim()
    .where_(job::status().eq("pending"))
    .order_by(job::dueAt().asc())
    .limit(50)
    .set(UpdateJobInput {
        status: Some("claimed".to_owned()),
        owner: Some(worker_id.clone()),
        ..Default::default()
    })
    .run(&ctx)
    .await?; // Vec<Job>: the rows this call updated
```

| Method | Purpose |
| --- | --- |
| `.where_(filter)`, `.where_expr(expr)`, `.where_any(exprs)`, `.where_optional(opt)` | which rows may be claimed (none is required; relation filters and `in_` work) |
| `.order_by(clause)` | which rows are taken first; add the primary key as a tiebreaker for a total order |
| `.limit(n)` | the batch bound, **required**, `n >= 1`; a claim without one fails before any SQL runs |
| `.set(input)` | the patch applied to every claimed row (an `Update<Model>Input`): a lease instant, a claim token. The values are yours, not the database clock's |
| `.preview_sql()` | the approximate SQL, with placeholders for the filters, policy and ordering |
| `.run(&ctx)` | returns `Vec<M>`: exactly the rows updated, at most `n`, in no guaranteed order (which rows are picked does follow `ORDER BY`) |
| `.run_in_tx(&mut tx, &ctx)` | the same on your transaction; the locks live until you commit or roll back. Returns a `RunInTxOutcome<Vec<M>>` (`.value`), with the `AuditSink` fan-out and outbox drain left to you, as for `update_many` |

On the `.bind(ctx)` delegate the same builder has `.run()` and `.run_in_tx(&mut tx)`.

- **A short or empty batch is normal.** Rows another transaction holds are skipped, not waited
  for, so a claimer racing others gets disjoint rows and never blocks.
- **It behaves as `update_many`** otherwise: the update policy, the soft-delete filter, the
  `@version` bump, `@@audit` and `@@emit(updated)` apply per claimed row.
- **Only this model's rows are locked.** A relation filter renders as an `EXISTS` subquery,
  which `FOR UPDATE` does not extend into.
- Not included: a per-group limit before the global one (`limit_per`, per-tenant fairness for a
  dispatcher), which #1441 keeps open, and any SQLite form (no row locks). A server-side Rust
  builder like `insert_if_absent`: no REST route, RPC procedure or generated client.

## The database clock

*(unreleased on main, [cratestack#1530](https://github.com/cratestack/cratestack/pull/1530); Postgres only)*
`@default(now())` is the **application's** clock (`DateTime::now()` in the generated insert).
To stamp a value from the clock every replica shares, read the database's; each call returns
`cratestack::DateTime` and costs one round trip:

| Call | SQL | Use it for |
| --- | --- | --- |
| `tx.now().await?` | `clock_timestamp()` | stamping a signing time or lease expiry inside `db.transaction(..)`. It moves between statements, and is later than any commit the earlier statements waited for |
| `tx.transaction_now().await?` | `transaction_timestamp()` | one identical time across the transaction, or comparing with columns written with `now()` in it. It can precede a commit this transaction waited for, so do not use it to order events |
| `db.now().await?` | `clock_timestamp()` | the same clock read on a pooled connection (there is no transaction to share, so no `transaction_now` form). Generated on `Cratestack` and on the `@isolation` handle, where it reads on the pool, not the procedure's transaction |

Inside a transaction, read the clock after taking row locks if the stamp must order after the
writers that held them. For a value filled by Postgres at insert time, declare a database
function default instead (`@default(clock_timestamp())`, with `functions = ["clock_timestamp"]` in the
`datasource db` block).
Using the clock as a value inside `SET` or `WHERE` is not part of this change. No schema, REST,
RPC or client surface.

## Transaction options

*(unreleased on main, [cratestack#1534](https://github.com/cratestack/cratestack/pull/1534), refs [#1444](https://github.com/cratestack/cratestack/issues/1444); Postgres only, server-side Rust)*
`db.transaction(..)` takes no options and `run_in_isolated_tx` needs a pool and a raw
`sqlx::Transaction`. `db.transaction_with(options, async |tx| ..)` begins the same kind of
transaction with a level, a mode and timeouts set before the body's first statement. It is
generated on `Cratestack` and on the `@isolation` handle, and lives on the runtime in
`cratestack-sqlx` (re-exported by `cratestack-pg`). `TxOptions`, `Isolation` (an alias of the
`TransactionIsolation` enum above) and `RetryPolicy` are exported from `cratestack`.

```rust
use std::time::Duration;
use cratestack::{Isolation, TxOptions};

let options = TxOptions::new()
    .isolation(Isolation::RepeatableRead)
    .read_only()
    .lock_timeout(Duration::from_millis(250))
    .statement_timeout(Duration::from_secs(5));

let total = db
    .transaction_with(options, async |tx| {
        // every read here sees one snapshot; a write fails with SQLSTATE 25006
        Ok::<_, CratestackError>(42)
    })
    .await?;
```

| `TxOptions` method | Effect |
| --- | --- |
| `TxOptions::new()` | a plain transaction at the server's default level |
| `.isolation(level)` | `SET TRANSACTION ISOLATION LEVEL ..` right after `BEGIN` |
| `.read_only()` | `READ ONLY`; any write in the body fails with SQLSTATE `25006` |
| `.lock_timeout(Duration)` | a statement that waits longer for a lock fails with `55P03` |
| `.statement_timeout(Duration)` | a statement that runs longer fails with `57014` |
| `.expect_isolation(level)` | fail before the body runs unless the transaction is at `level` |

- The level and mode are one `SET TRANSACTION`. The two timeouts are
  `set_config(.., true)` (`SET LOCAL`), so `COMMIT` or `ROLLBACK` resets them and a pooled
  connection never carries them. A timeout rounds up to whole milliseconds, `Duration::ZERO`
  means no limit, and more than `i32::MAX` milliseconds is a `Validation` error. Setting
  `.isolation(a)` and `.expect_isolation(b)` with `a != b` is a `Validation` error too.
- **Asserting the level.** `.expect_isolation(level)` is for a level you did not set here but
  must not be silently different: a server `default_transaction_isolation`, or a procedure's
  transaction. The same checks are on the handle: `tx.isolation_level().await?` returns the
  `Isolation` the transaction runs at, and `tx.assert_isolation(level).await?` fails unless
  it matches. A mismatch is `CratestackError::Internal` (a 500: wiring, not user input) whose
  text names the actual and the expected level. There is no dedicated error variant yet.
- **Inside an `@isolation` procedure**, `transaction_with` is a savepoint of the procedure's
  transaction, whose level, mode and timeouts were fixed at `BEGIN`. Only
  `.expect_isolation(..)` is accepted there and checks the procedure's level; any other option
  is an `Internal` error, not a silent no-op.
- **SQLite.** Nothing is added to `cratestack-rusqlite`: SQLite has no isolation levels,
  statement timeout or read-only transaction option, and the embedded runtime has no
  `db.transaction(..)` combinator. `with_connection` hands out the `rusqlite::Connection`,
  which already has `transaction()` and `savepoint()`.

## Savepoints

*(unreleased on main, [cratestack#1534](https://github.com/cratestack/cratestack/pull/1534); Postgres only)*
A unit of work inside a transaction that can fail without failing the transaction. On `Ok` the
savepoint is released and its work stays in the transaction. On `Err` the transaction rolls
back to the savepoint, the error is returned, and the outer transaction stays usable.

```rust
db.transaction(async |tx| {
    tx.set_local("a24.status_role", "operator").await?;
    // a refused unit does not undo the caller's other work
    let outcome = tx
        .savepoint(async |sp| {
            // writes through `sp`, which is the same `Tx`
            Ok::<_, CratestackError>(())
        })
        .await;
    if let Err(CratestackError::Conflict(_)) = outcome {
        // fall back to something else; the transaction is still alive
    }
    Ok::<_, CratestackError>(())
})
.await?;
```

- The body is an `AsyncFnOnce(&mut Tx)` and gets the same `Tx`, so savepoints nest.
- If the body swallows a failed statement and returns `Ok`, the transaction is already aborted
  and the `RELEASE` fails with `25P02`. That error is returned, so a half-failed unit is never
  reported as done.
- Dropping the future mid-body leaves the savepoint open. Drop the transaction (roll it back)
  rather than carrying on with it.

## Retrying a whole transaction

*(unreleased on main, [cratestack#1534](https://github.com/cratestack/cratestack/pull/1534); Postgres only)*
`db.transaction_with_retry(options, policy, async |tx| ..)` is `transaction_with` run again
from scratch while the failure matches the policy and attempts remain. A failure at `COMMIT`
(Postgres can raise `40001` there) is retried too, and the last error is returned as is.

```rust
use cratestack::{Isolation, RetryPolicy, TxOptions};

db.transaction_with_retry(
    TxOptions::new().isolation(Isolation::Serializable),
    RetryPolicy::serialization_failures(4),
    async |tx| {
        // read, decide, write
        Ok::<_, CratestackError>(())
    },
)
.await?;
```

| `RetryPolicy` constructor | Retries on |
| --- | --- |
| `RetryPolicy::serialization_failures(n)` | `40001` and `40P01`, up to `n` attempts |
| `RetryPolicy::on(n, ["55P03", ..])` | the SQLSTATEs you name, up to `n` attempts |
| `RetryPolicy::none()` | nothing: one attempt |

- `max_attempts` is clamped to `1..=10` (`MAX_ATTEMPTS_CEILING`). The pause before the next
  attempt is `backoff * attempt`; the default `backoff` is 10 ms, set it with
  `.backoff(Duration)`. It is linear, with no jitter.
- The SQLSTATE is read from the typed database error, never from its text. The untyped
  `CratestackError::Database(String)` is matched only for the two classic codes `40001` and
  `40P01`, as [`@isolation`](#procedure-level-isolation) does.
- **The body runs once per attempt.** It is an `AsyncFn`, so it can be called again and cannot
  consume what it captures. Do not do anything a rollback cannot undo inside it, such as an
  object-store upload, an HTTP call or a message send: do it before the call, or after it
  returns `Ok`. Staging the effect in the database (an outbox row) is safe. There is no hook yet
  to register an effect to run once after the commit.
- Inside an `@isolation` procedure, a policy with more than one attempt is an `Internal`
  error: the procedure has its own retry loop around the whole procedure.

## Transaction-local settings

*(unreleased on main, [cratestack#1533](https://github.com/cratestack/cratestack/pull/1533), refs [#1451](https://github.com/cratestack/cratestack/issues/1451); Postgres only)*
A trigger or SQL function that reads `current_setting('a24.status_role', true)` needs a value
set on the same transaction. `PgPoolConfig::session_setting` is per pool connection, so it
cannot feed one. `tx.set_local(name, value)` runs `SELECT set_config($1, $2, true)` on the
transaction's own connection: later statements and triggers of the transaction see it, and
Postgres discards it at `COMMIT` or `ROLLBACK`.

```rust
db.transaction(async |tx| {
    tx.set_local("a24.status_role", "settlement").await?;
    tx.set_local("lock_timeout", "2s").await?; // built-in settings work too
    // a trigger on a write below reads current_setting('a24.status_role', true)
    Ok::<_, CratestackError>(())
})
.await?;
```

- The value is any `impl AsRef<str>`; settings are text. Name and value are both bound
  parameters, never interpolated.
- The name is validated before any round trip: `identifier` or dot-separated
  `prefix.identifier` parts, ASCII letters, digits and `_`, no part starting with a digit, at
  most 128 characters. Anything else, a quoted or non-ASCII name included, is
  `CratestackError::BadRequest`. This is stricter than Postgres on purpose.
- A bad value for a built-in setting is Postgres' own database error.
- After the transaction that set it has ended on the same connection, a custom setting can read
  back as `''` rather than NULL. Read it with `current_setting(name, true)` and treat `''` as
  unset.
- Inside an [`@isolation` procedure](#procedure-level-isolation), `db.transaction` is a
  savepoint: a setting made in a rolled-back savepoint is reverted, and otherwise lasts until
  the outer transaction ends.
- Not here: the schema-declared, typed call of a named SQL function (`tx.call_fn(..)`, scalar
  or table-returning), which #1451 keeps open pending a schema syntax decision, and any SQLite
  form (no `set_config`).

All four are server-side Rust APIs. There is no schema, REST, RPC or generated-client surface.

## What this is not

1. not a replacement for application-level conflict handling — some
   business logic genuinely needs the user to re-confirm after a stale
   read; the retry loop is the safety net, not the policy
2. not a distributed transaction coordinator — PG isolation only applies
   inside one database
3. not free — `Serializable` adds locking overhead; benchmark before
   applying it to read-heavy procedures

## Read Next

1. [Optimistic locking](./optimistic-locking) — row-level version checks complement transaction-level isolation
2. [Idempotency](./idempotency) — duplicate-execution protection at the request boundary
