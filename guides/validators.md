---
title: Validators
description: Runtime validation attributes for Create/Update inputs and procedure arguments — `@length`, `@items`, `@range`, `@email`, `@regex`, `@uri`, `@iso4217`.
---

# Validators

Validators reject malformed input at the framework boundary — before the
mutation reaches the database, before the audit row is written, before any
policy fires. The macro-generated `validate(&self)` implementation runs on
every Create or Update input.

## Available attributes

| Attribute   | Applies to         | Behaviour                                                  |
|-------------|--------------------|------------------------------------------------------------|
| `@length`   | `String`, `Bytes`  | Rejects shorter than `min` or longer than `max`            |
| `@items`    | list fields (`T[]`) | Rejects a list with more than `max` items                  |
| `@range`    | `Int`, `Decimal`   | Rejects below `min` or above `max` (inclusive)             |
| `@email`    | `String`           | Pragmatic shape check — single `@`, non-empty local/domain |
| `@regex`    | `String`           | Pattern compiled once, matched on every input              |
| `@uri`      | `String`           | Rejects values that fail `url::Url::parse`                 |
| `@iso4217`  | `String`           | Accepts only 3 ASCII uppercase letters                     |

Each attribute is composable. A field can declare multiple validators and
the macro emits them in source order.

## Examples

```cstack
model Member {
  id Int @id
  email String @email @length(min: 3, max: 254)
  currency String @iso4217
  slug String @regex("^[a-z0-9-]+$")
  amount Decimal @range(min: 0, max: 1000000)
}
```

## Error shape

Validation failures surface as `CratestackError::Validation(message)`, code
`VALIDATION_ERROR`, HTTP status `422 Unprocessable Entity`.

The public message **never echoes the rejected value**. A bank rejecting
`super-secret@bank` for malformed email returns:

```http
HTTP/1.1 422 Unprocessable Entity

field 'email' is not a valid email address
```

This is a deliberate choice: validation errors land in 4xx logs the same
way 4xx responses do, and banks treat 4xx logs as searchable indefinitely.
Echoing the user-supplied value into the message would leak PII into log
storage that doesn't enforce the same retention rules as the database.

## `@items`: how many items a list may hold

`@items(max: n)` limits the number of items in a list field: a list column of
a model (a Postgres array, `labels String[]`) or a list field of a `type` that
a procedure takes as an argument. `n` is a whole number from 1 up; exactly `n`
items pass and `n + 1` is rejected, with the same `422` and the same message
shape as a text that is too long, naming the field by its path in the request:

```cstack
type Line {
  sku   String @length(min: 1)
  notes String[] @items(max: 2)
}

type Basket {
  lines Line[] @items(max: 200)
}

type Receipt {
  accepted Int
}

procedure placeOrder(args: Basket): Receipt
  @allow(auth() != null)
```

```http
HTTP/1.1 422 Unprocessable Entity

field 'args.lines[1].notes' item count 3 exceeds maximum 2
```

It runs where the other validators run, before `@allow`, over REST, RPC and
MCP alike, for a list at any depth (a list inside an item of another list is
named by its full path). The list is counted before any of its items is
checked, so an over-long list is refused without validating its items.

**`@items` is no protection against a large body.** The request body is decoded
in full, every item of the list included, before the list is counted, so a body
far over the limit is still read into memory and only then refused. What bounds
that work is the request body limit: the `body_limit_bytes` argument of the
generated `router()` and `rpc_router()` (the examples pass
`cratestack::DEFAULT_BODY_LIMIT_BYTES`, 2 MiB), and 4 MiB on the MCP
Streamable HTTP server. Set those for that purpose; use `@items` for the rule
about how many items the schema allows.

Only `max` exists. `@items(min: 1)`, `@items(max: 0)`, a negative or fractional
number, a number past `4294967295`, a repeated `max` or a second `@items` on the
same field are refused by `cratestack check`, as is `@items` on a field that is
not a list or on a to-many relation. `@length` counts the characters of a
`String` (or the bytes of a `Bytes`) and is refused on a list with a message
that points here. A list with no `@items` has no limit, as before, and an
omitted list on an update is not checked. A field that clients never send
(`@readonly`, `@server_only`) accepts `@items` and never checks it, as `@length`
does on such a text field. `@items` has no SQL form, so it is not eligible for
`@db_enforce`, and the generated MCP tool schemas do not carry it as
`maxItems`.

**Adding `@items` moves the schema's own digest**, as any change of the schema
does (`SCHEMA_SHA256` is taken over the whole schema, attributes included); the
per-op contract digests that signed clients use do not move. So an existing
embedded store built before the edit is refused by `bootstrap`, and
`bootstrap_or_reset` **empties it**. Servers log a schema mismatch for clients
built earlier. The tables themselves are unchanged.

::: warning Breaking: `@length` on a list field
Until now `cratestack check` accepted `@length` on a model's `String[]` field, where it
enforced nothing (a server crate failed to compile; a client crate built). It is refused
now, with a message that names `@items`. Replace `@length(max: n)` on a list with
`@items(max: n)`. A model field has no way to limit each text in its list; in a
`type` or an argument, take a list of a `type` whose text carries `@length`.
:::

*(Unreleased; it ships with the next release.)*

## `@range` on Decimal

`@range(min, max)` accepts integer bounds (the parser only takes i64
literals). On a Decimal field the bounds are promoted to `Decimal` at
runtime and compared exactly — `@range(min: 0)` on `amount Decimal`
rejects `-0.01`, not just `-1`.

Fractional bounds (`@range(min: 0.01)`) require a separate parser change
and are tracked outside the banking-readiness track.

## `@regex`

Patterns are validated at macro expansion time — a malformed regex fails
the build, not the request. The compiled `Regex` lives in a
`std::sync::LazyLock` so each unique pattern compiles once per process.

The argument is an ordinary `.cstack` string literal, so backslashes are
escaped: write `\\` for one backslash. To match a literal `+`, write
`@regex("^\\+[0-9]{6,15}$")`, which is the regex `^\+[0-9]{6,15}$`; for a digit
class write `"\\d"`. The recognised escapes are `\\`, `\"`, `\'`, `\n`, `\r` and
`\t`; any other backslash sequence (a bare `\d`, say) is a schema error that
names the fix. A character class such as `[+]` needs no escaping at all.

::: warning Changed in 0.19.6 (cratestack#1314)
Earlier releases only stripped the quotes, so `"\\+"` meant "one or more
backslashes" and a single `"\d"` worked by accident. Schemas written either way
need updating.
:::

## `@email`

Validates only the shape:

1. exactly one `@`
2. non-empty local part
3. non-empty domain part
4. at least one `.` in the domain
5. no whitespace anywhere

This is intentionally minimal. Banks running KYC validate at a deeper
layer; the framework only rejects values that are obviously not addresses.
RFC 5322 quoted local parts and IP literals are rejected — those forms
banks rarely accept anyway.

## `@iso4217`

Three ASCII uppercase letters. The framework does **not** check the value
against the registered ISO 4217 list — that table churns. Banks pin
allowed currencies via a separate allow-list or a policy check.

## Database-level enforcement (`@db_enforce`)

Validators are app-level by default — they run in the framework-generated `validate(&self)` and the database has no record of them. That is the right default for `@email`, `@uri`, and complex `@regex` patterns: those rely on host-language parsers, and expressing them in SQL means a regex approximation that drifts from the Rust behavior.

For validators whose semantics translate cleanly to SQL, opt into database-level CHECK constraints with `@db_enforce`. It's a field-level attribute — it goes inline on the field, next to the other field attributes like `@range`/`@iso4217`, not on its own line at the model level:

```cstack
model Member {
  amount   Decimal @range(min: 0, max: 1000000) @db_enforce
  currency String  @iso4217                     @db_enforce
  email    String  @email                       // app-only — @email is not eligible
}
```

Eligible validators: `@range`, `@length`, `@iso4217`. Non-eligible: `@email`, `@uri`, `@regex`, `@items`. `cratestack check` refuses `@db_enforce` when no eligible validator stands beside it on the field: with only `@email`, `@uri`, `@regex` or `@items`, or with none, it is an error and no constraint is written.

When set, the migration generator ([ADR 0004](../internals/schema-diff-adr#validator-promotion)) emits a `CHECK` constraint with a predictable name (`<table>_<field>_<validator>_check`) alongside the column. A `CHECK` on a table that the same migration creates is `safe`, because that table has no rows yet *(Since 0.16.0, [cratestack#1129](https://github.com/cratestack/cratestack/issues/1129).)* Once a table exists, validator changes flow through the diff engine:

* **Dropping the attribute** — safe.
* **Loosening** the rule (widening a range) — the diff engine writes this as a drop and a re-add, and labels the migration `blocking`, so it gets a scaffolded `up.pre.sql`. No existing row can violate a wider bound, so there is nothing for that file to fix.
* **Tightening** the rule (narrowing a range) — `blocking`, not lossy. Rows outside the new bound would fail the new `CHECK`, so resolve them in `up.pre.sql` first. `--allow-destructive` does not apply here.
* **Adding `@db_enforce`** to a field that previously lacked it — `blocking`, for the same reason: data written before the constraint existed may not satisfy it.

Defense-in-depth — app validators still run before the request reaches the database. `@db_enforce` is the safety net for non-framework writers (direct SQL, replication tools, sibling services). For banking workloads where the storage tier must enforce invariants independently, prefer `@db_enforce` on every eligible validator.

**Error path:** a CHECK violation surfaces as a constraint error from the database driver and is mapped to `CratestackError::Internal` by default, not the 422 contract documented above. Validators run app-side first specifically so the 422 path remains the user-facing surface; `@db_enforce` violations are the "should be unreachable" backstop.

## Composition with policies

Validation runs **before** policy evaluation. A request that fails
`@email` is rejected with 422 without ever reaching `@@allow("create",
...)`. This keeps policy code free of input-shape concerns.

## When to add them

Add validators when:

1. the field has a wire format constraint that can be checked in isolation (email, currency code, slug regex)
2. the field carries a domain bound (non-negative amounts, capped quantities)
3. the value reaches downstream systems that have stricter parsing than the database type

Skip validators when:

1. the check needs database state (uniqueness, foreign key reachability) — that's a policy concern
2. the rule depends on the caller's role — that's a policy concern
3. the column is generated server-side (`@version`, `@default(auth().id)`)

## Read Next

1. [Field attributes](../reference/field-attributes) — the broader attribute surface
2. [Auth provider](./auth-provider) — policies run after validators
3. [ADR 0004: Schema diff and migration generation](../internals/schema-diff-adr#validator-promotion) — how `@db_enforce` flows through migration generation
