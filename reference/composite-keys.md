---
title: Composite Keys
description: Multi-column `@@id([...])` primary keys and `@@unique([...])` unique constraints — syntax, emitted DDL, and and what the macros support.
---

# Composite Keys

Two model-level attributes take a bracketed, ordered list of local field
names instead of applying to a single field:

* `@@id([...])` — the model's primary key spans every listed column.
* `@@unique([...])` — a unique constraint spans every listed column. A
  model may declare several.

Both share the same syntax and the same field-name rules — at least two
fields, no repeats, every name must resolve to a real scalar field on the
model (not a relation, not a field carrying `@readonly` / `@server_only`
on `@@id`'s case) — but they differ in what they unlock today. The
two-field floor has exactly one exception: `@@unique([x], where: "...")`,
a single-column [partial index](./field-attributes#partial-indexes).

```cstack
model AccountMembership {
  accountId String
  subject   String
  active    Boolean

  @@id([accountId, subject])
}

model Application {
  id          String @id
  tenantId    String
  name        String
  environment String

  @@unique([tenantId, name, environment])
}
```

Column order is part of the emitted constraint for both, but only
`@@unique`'s reordering is actually tracked as a schema change today:
reordering a `@@unique([...])` list changes the generated index name
(`applications_tenant_id_name_environment_key`, following the same
`<table>_<column>_key` convention as field-level `@unique`), and
`cratestack migrate diff` — which matches indexes by name — sees that
as a real change and emits a drop-and-recreate, not a no-op.
`@@id([...])` has no equivalent mechanism: the diff engine represents a
primary key as a per-column boolean flag, not an ordered column list, so
reordering a composite `@@id([...])` changes nothing `migrate diff` can
see and it emits no op at all for the reorder — tracked as
[issue #536](https://github.com/cratestack/cratestack/issues/536). Don't
rely on reordering a `@@id([...])` list to produce a migration.

## `@@id([...])` — composite primary key

`cratestack-migrate` emits a real multi-column `PRIMARY KEY` constraint
for it, and `cratestack check` validates the field list at authoring
time. Both backends are covered.

### Typed Postgres builders *(unreleased on main, after 0.24.0, [cratestack#1565](https://github.com/cratestack/cratestack/pull/1565), refs [#1449](https://github.com/cratestack/cratestack/issues/1449))*

A model declaring `@@id([...])` compiles with
`include_server_schema!("…", db = Postgres)` and nowhere else. The macro
generates a key struct, `<Model>Key`, in `models`, with one public named
field per key column in declaration order, a `new(..)` constructor and
`From<(A, B)>` for a tuple. It implements `PgKey`
(`cratestack-sqlx`, re-exported by `cratestack-pg`), the bound the
single-row builders take in place of a scalar key.

From `crates/cratestack-pg/tests/fixtures/composite_key.cstack`:

```cstack
model JobTransition {
  jobId Int
  seq Int
  state String
  note String?

  @@id([jobId, seq])

  @@allow("read", auth() != null)
  @@allow("create", auth() != null)
  @@allow("update", auth() != null)
  @@allow("delete", auth().id == 1)
}
```

From `crates/cratestack-pg/tests/composite_key.rs`:

```rust
use cratestack_schema::models::JobTransitionKey;

let db = cratestack_schema::Cratestack::builder(pool.clone()).build();

// Both forms name the same row.
let found = db.job_transition()
    .find_unique(JobTransitionKey::new(1, 2))
    .run_in_tx(&mut tx, &ctx)
    .await?;
let by_tuple = db.job_transition().find_unique((2, 1).into()).run_in_tx(&mut tx, &ctx).await?;

db.job_transition()
    .update(JobTransitionKey::new(1, 2))
    .set(UpdateJobTransitionInput { state: Some("done".to_owned()), ..Default::default() })
    .run_in_tx(&mut tx, &ctx)
    .await?;

// The scoped path takes the same key; policies still gate it.
let scoped = db.job_transition().bind(operator(2));
scoped.delete(JobTransitionKey::new(5, 1)).run().await; // denied by @@allow("delete", …)
```

`find_unique`, `create`, `update`, `delete` and `upsert` take the key on
the pool, on `bind(ctx)` and in `run_in_tx`. `claim` and the
`update_many` / `delete_many` / `insert_if_absent` paths use the whole
key, and `find_many` orders by every key column as the tie-break. Policies,
the `@version` probe and the audit before-image are keyed on every key
column.

### Typed embedded (SQLite) builders *(unreleased on main, after 0.24.0, [cratestack#1571](https://github.com/cratestack/cratestack/pull/1571), refs [#1449](https://github.com/cratestack/cratestack/issues/1449))*

`include_embedded_schema!` accepts `@@id([...])` too. The key type is the
same generated `<Model>Key` (named fields in declaration order, `new(..)`,
`From<(A, B)>`), and the embedded runtime's bound for it is the new
`SqliteKey` trait in `cratestack-rusqlite`. A blanket impl covers every
single-column key, so a model with a plain `@id` is unchanged.

From `crates/cratestack-sqlite/tests/fixtures/composite_key.cstack`:

```cstack
datasource db {
  provider = "sqlite"
  url = env("DATABASE_URL")
}

model JobTransition {
  jobId Int
  seq Int
  state String
  note String?

  @@id([jobId, seq])
}
```

Condensed from `crates/cratestack-sqlite/tests/composite_key.rs`:

```rust
use cratestack_rusqlite::ModelDelegate;
use cratestack_schema::models::{JobTransition, JobTransitionKey};

let db = ModelDelegate::<JobTransition, JobTransitionKey>::new(&runtime, &JOB_TRANSITION_MODEL);

let found = db.find_unique(JobTransitionKey::new(1, 2)).run()?;
let by_tuple = db.find_unique((2, 1).into()).run()?;
```

`find_unique` (and the projected `find_unique`), `create`, `update`,
`delete` and `upsert` take the key, and each one matches **every** key
column, so a shared key part never aliases another row. `upsert`'s conflict
target is all the key columns. The generated DDL declares a table-level
`PRIMARY KEY (job_id, seq)`. The embedded layer enforces no policies, so the only refusals
are the table's own: the primary key and a key that matches no row.

### What is still not supported

- **No wire surface.** A composite model gets no REST routes, no RPC
  operations, no `OPS` / `ROUTE_TRANSPORTS` entry and no generated client
  method, in any of the three client generators.
- **Only `db = Postgres` and the embedded runtime.**
  `include_server_schema!(…, db = None)`, `include_client_schema!` and the CLI
  generators (`generate-typescript`, `generate-dart`, …) still reject
  `@@id([...])` with a compile or generator error that points at
  [issue #1449](https://github.com/cratestack/cratestack/issues/1449).
- **Batch operations keep the scalar key bound.** Passing a composite key
  to one is a compile error.
- **No composite foreign keys.** A relation still names exactly one local
  field and one reference.

## `@@unique([...])` — composite unique constraint

`cratestack-migrate` emits `CREATE UNIQUE INDEX <table>_<col1>_<col2>_key
ON <table> (<col1>, <col2>)` for each declared `@@unique([...])`, on both
Postgres and SQLite — the same DDL a hand-written unique index would
produce. `cratestack check` validates it the same way as `@@id([...])`.

Unlike `@@id`, this one compiles through every entry macro without
complaint — there's no ORM-level feature depending on it yet, so there's
nothing to reject.

`@@unique([...])` also accepts a `where: "<sql predicate>"` argument,
declaring a **partial** unique index — and that is the one case where a
single-field `@@unique` is accepted rather than redirected to the
field-level `@unique` shorthand. See
[partial indexes](./field-attributes#partial-indexes) for the
rule and the emitted DDL.

### What it enables today

A real, enforced database constraint. This matters beyond integrity:
Postgres will only accept `INSERT ... ON CONFLICT (a, b, c) DO UPDATE`
when a unique index over exactly that tuple exists, so a hand-written
idempotent upsert targeting a composite key now has something to
conflict on.

```sql
INSERT INTO applications (id, tenant_id, name, environment, ...)
VALUES ($1, $2, $3, $4, ...)
ON CONFLICT (tenant_id, name, environment)
DO UPDATE SET ...;
```

### Upserting on a composite unique key

[`.upsert(...)`](../guides/upsert) defaults to conflict-targeting the
primary key, but it also accepts an explicit `ConflictTarget` so it can
target a `@@unique([...])` tuple instead — this shipped in v0.3.3
([issue #28](https://github.com/cratestack/cratestack/issues/28)), it is
not a future addition. Call `.on_conflict(...)` with
`ConflictTarget::Columns(&[...])`, naming exactly the columns behind the
unique index:

```rust
client
    .application()
    .upsert(input)
    .on_conflict(ConflictTarget::Columns(&["tenant_id", "name", "environment"]))
    .run(&ctx)
    .await?;
```

`ConflictTarget` is defined in `cratestack-sql` and threaded through the
`.on_conflict(...)` builder method in `cratestack-sqlx`. The named
columns must form a `UNIQUE` constraint/index on the target table
(exactly what `@@unique([...])` emits), or Postgres will reject the
`ON CONFLICT` clause at runtime. The same builder method and
`ConflictTarget` are available on the embedded (rusqlite) path too, so
this isn't a Postgres-only capability.

### Targeting a partial unique index

Postgres refuses to infer a **partial** unique index from an unpredicated
`ON CONFLICT (<cols>)`, so targeting one requires restating its
predicate. `.where_index("<predicate>")` attaches it:

```rust
client
    .payment()
    .upsert(input)
    .on_conflict(
        ConflictTarget::columns(&["idempotency_key"])
            .where_index("idempotency_key IS NOT NULL"),
    )
    .run(&ctx)
    .await?;
```

The predicate is a compile-time `&'static str`, the same
no-runtime-value-path posture `@@index`'s `using` / `opclass` already
take. It must match the predicate on the
[`@@unique([...], where: "...")`](./field-attributes#partial-indexes)
declaration that emitted the index.

Pairing a predicate with `ConflictTarget::PrimaryKey` is a runtime
`Validation` error rather than a silently dropped predicate — a primary
key index is never partial. The invalid combination is deliberately
representable so it is rejected with a message instead of being
unwriteable.

::: info
`ConflictTarget` grew from two variants to four in 0.8.14 and is now
`#[non_exhaustive]`. Construction is unaffected — `PrimaryKey`,
`Columns(...)` and the `.columns(..).where_index(..)` builder all work as
before. Only external code that `match`es `ConflictTarget`
**exhaustively without a wildcard arm** needs a `_ =>` arm added.
:::

There's still no query-builder helper for "look up by this tuple" on a
composite `@@unique` — finding a row by it is a hand-written `WHERE`
clause — but upserting on one is fully supported today. (A composite
`@@id` does have one: the [`<Model>Key`](#typed-postgres-builders-unreleased-on-main-after-0-24-0-cratestack-1565-refs-1449) builders above.)

## Read Next

1. [Migrations](../guides/migrations) — how `cratestack migrate diff`
   turns schema changes into the SQL these constraints compile to
2. [Field Attributes](./field-attributes) — the single-field `@id` /
   `@unique` these compose with
3. [Upsert](../guides/upsert) — `.on_conflict(...)` and composite-key
   conflict targets
