---
title: Search with Filters — FindMany<Model>
description: FindMany<Model> — a typed, per-model search-with-filters procedure argument, generated from the same field accessors the REST list route already uses. Also, unreleased on main, the Rust builders for grouped aggregates, latest-per-parent / `DISTINCT ON` / tuple-keyset reads, null-safe equality and `update_many` / `delete_many` set expressions and bounded batches.
---

# Search with Filters — `FindMany<Model>`

A generated model's list route already takes `where`/`sort` query
parameters, but that's REST-only, untyped (a string grammar), and tied
to a plain CRUD list. `FindMany<Model>` gives a **procedure** the same
filtering and sorting capability as a real, typed argument — usable
over REST or RPC, and composable with a procedure's own business logic
before or after the query runs.

## Schema syntax

```cstack
model Post {
  id Int @id
  title String
  subtitle String?
  published Boolean
  authorId Int

  @@allow("read", auth() != null)
}

procedure searchPosts(query: FindMany<Post>): Post[]
  @allow(auth() != null)
```

Constraints enforced at parse/check time:

1. `FindMany<T>` is valid only in procedure-argument position — a model
   field, a `type` block field, or a procedure return type can't use it.
2. `T` must be a declared `model`, not a `type` block. Filtering needs a
   real table's columns; a `type` has none.

## What gets generated

For every model in the schema (unconditionally — same as
`Create<Model>Input`/`Update<Model>Input`, whether or not any procedure
actually declares a `FindMany<Model>` argument), the server composer
generates four things:

- **`<Model>Where`** — one optional filter per filterable scalar field.
  `PostWhere { id: Option<FieldFilterInput<i64>>, title: Option<FieldFilterInput<String>>, ... }`
- **`<Model>SortField`** — an enum with one variant per scalar field
  (unlike filtering, ordering has no type restriction).
- **`<Model>OrderByClause`** — `{ field: <Model>SortField, direction: SortDirection }`.
- **`<Model>FindManyInput`** — `{ where: Option<<Model>Where>, orderBy: Option<Vec<<Model>OrderByClause>> }`, what the `FindMany<Model>` argument actually decodes into, plus a
  `build_<model>_query_from_find_many(db, input)` function that turns a
  decoded input into a ready-to-run query builder.

`<Model>Where` and `<Model>SortField` have no member for a `@server_only`
field *(since 0.13.0)*. Both are
decoded from the caller's request, and from v0.7.0 through v0.12.0 a
`FindMany` argument let any caller test and sort by a `@server_only` value
([GHSA-ch54-jqw2-vpp5](https://github.com/cratestack/cratestack/security/advisories/GHSA-ch54-jqw2-vpp5)).
Now a `where` key naming one is ignored like any unknown key, and an
`orderBy` field naming one does not decode. Server code that must filter
or sort by such a field uses the typed builders directly
(`<model>::<field>().eq(..)`, `.order_by(<model>::<field>().asc())`), which
read no request.

None of this duplicates the REST list route's filter grammar or
field-name validation — `<Model>Where::to_filters()` calls straight
into the same `FieldRef` field accessors (`super::post::title()`,
`super::post::published()`, …) the REST `?where=` route and every other
typed query already use. A field that's invalid to filter on is a
compile error (it's a struct field, not a string a caller could
mistype), not a runtime `400`.

In your procedure implementation:

```rust
impl cratestack_schema::procedures::ProcedureRegistry for Procedures {
    async fn search_posts(
        &self,
        db: &cratestack_schema::Cratestack,
        ctx: &CratestackContext,
        args: cratestack_schema::procedures::search_posts::Args,
    ) -> Result<Vec<cratestack_schema::Post>, CratestackError> {
        cratestack_schema::build_post_query_from_find_many(db, &args.query)
            .run(ctx)
            .await
    }
}
```

## Filter operators

The six named filter types below (`StringFilter`, `NumberFilter`, etc.) are
what the **TypeScript and Dart generated clients** expose — one interface/class
per scalar family, each with only the operators that make sense for it. The
**Rust** side is different: every `<Model>Where` field, regardless of scalar
type, is the same single generic `FieldFilterInput<V>` (as shown above,
`PostWhere { id: Option<FieldFilterInput<i64>>, title: Option<FieldFilterInput<String>>, ... }`)
— there's one Rust type, not six, and it carries every operator field
(`eq`, `ne`, `in`, `lt`, `lte`, `gt`, `gte`, `contains`, `starts_with`, `is_null`)
regardless of `V`, whether or not they're meaningful for that particular `V`.
The table below reflects which operators the TypeScript/Dart clients
actually surface per scalar family — it does not describe distinct Rust
types.

Every generated TypeScript/Dart `<Model>Where` field is one of six shared filter shapes, matching
whichever operators actually make sense for that scalar type:

| Filter | Fields | Applies to |
|---|---|---|
| `StringFilter` | `eq`, `ne`, `in`, `lt`, `lte`, `gt`, `gte`, `contains`, `startsWith`, `isNull` | `String`, `Cuid` |
| `NumberFilter` | `eq`, `ne`, `in`, `lt`, `lte`, `gt`, `gte`, `isNull` | `Int`, `Float` |
| `BooleanFilter` | `eq`, `ne`, `in`, `isNull` | `Boolean` |
| `UuidFilter` | `eq`, `ne`, `in`, `lt`, `lte`, `gt`, `gte`, `isNull` | `Uuid` |
| `DateTimeFilter` | `eq`, `ne`, `in`, `lt`, `lte`, `gt`, `gte`, `isNull` | `DateTime` |
| `DecimalFilter` | `eq`, `ne`, `in`, `lt`, `lte`, `gt`, `gte`, `isNull` | `Decimal` |

Notes:

- `contains`/`startsWith` exist only on `StringFilter` — the only two
  types `FieldRef`'s own `.contains()`/`.starts_with()` are implemented
  for.
- `isNull` only makes sense (and is only offered by the generated
  client types) for a field declared `?` in the schema — a required
  field is never null, so there's nothing to test.
- `Json`, `Bytes`, enum, and custom `type` fields aren't filterable at
  all — `<Model>Where` simply has no field for them, matching the
  untyped REST `?where=` route's own coverage.
- A list field (`String[]`, `Int[]`, ...) is left out of the typed `where`
  in Rust, TypeScript and Dart: `eq`, `in` and `lt` there would compare
  whole arrays. See [List fields](#list-fields-any-of-and-has).
- Relation fields aren't filterable either — `PostWhere` only ever
  covers `Post`'s own scalar columns, not `author.name`.

## Wire format

Structured JSON, not a string grammar — a `FindMany<Post>` argument
serializes as:

```jsonc
{
  "query": {
    "where": {
      "published": { "eq": true },
      "title": { "contains": "release" }
    },
    "orderBy": [
      { "field": "publishedAt", "direction": "desc" },
      { "field": "title", "direction": "asc" }
    ]
  }
}
```

Every operator a filter doesn't set is simply absent (or `null`) — the
caller only sends what it's actually filtering on. Multiple operators
on the same field combine with AND (`{ "gte": 10, "lt": 100 }` means
"between 10 and 100"); multiple filtered fields also combine with AND.

**`orderBy` is a list of `{ field, direction }` clauses, not a
field-keyed object.** A JSON object's key order isn't guaranteed to
survive every parser — `serde_json::Map` alphabetizes keys by default,
and other languages' map/dict implementations make no ordering promise
either. A list is the only shape that reliably preserves "sort by
`published` first, then `title`" instead of silently becoming "sort by
`title` first."

This is identical over REST and RPC: on `transport rpc`, `query` is
just another key in the unary call's `input` object
(`{"op": "procedure.searchPosts", "input": {"query": {...}}}`) — see
[RPC transport](./rpc-transport) for the general request/response
envelope this composes with.

## Composing with pagination

`FindMany<Model>` and [`PageInput`](./pagination#procedure-arguments-pageinput)
are separate, orthogonal arguments — filtering/sorting is one concern,
pagination is another:

```cstack
procedure searchPosts(query: FindMany<Post>, page: PageInput): Page<Post>
```

There's no single convenience method that combines them — `FindMany<'a,
M, PK>`'s `.limit()`/`.offset()` slice the result set, but computing
`totalCount` for the `Page<T>` envelope is a second, separate query,
same as a generated `@@paged` list route's own handler does it. Reuse
`<Model>Where::to_filters()` against both the list query and a
`.aggregate().count()` query so the same predicate applies to both:

```rust
impl cratestack_schema::procedures::ProcedureRegistry for Procedures {
    async fn search_posts(
        &self,
        db: &cratestack_schema::Cratestack,
        ctx: &CratestackContext,
        args: cratestack_schema::procedures::search_posts::Args,
    ) -> Result<cratestack::Page<cratestack_schema::Post>, CratestackError> {
        let (limit, offset) = args.page.resolve(50);
        let filters = args
            .query
            .r#where
            .as_ref()
            .map(|where_| where_.to_filters())
            .unwrap_or_default();

        let items = cratestack_schema::build_post_query_from_find_many(db, &args.query)
            .limit(limit)
            .offset(offset)
            .run(ctx)
            .await?;

        let total_count = db
            .post()
            .aggregate()
            .count()
            .where_any(filters)
            .run(ctx)
            .await?;

        Ok(cratestack::Page::new(
            items,
            cratestack::PageInfo {
                limit: Some(limit),
                offset: Some(offset),
                has_next_page: offset + limit < total_count,
                has_previous_page: offset > 0,
            },
        )
        .with_total_count(Some(total_count)))
    }
}
```

See [Pagination](./pagination) for the full `Page<T>`/`PageInfo`
contract this mirrors.

## Grouped aggregates

*(unreleased on main, [cratestack#1529](https://github.com/cratestack/cratestack/pull/1529), first slice of [#1446](https://github.com/cratestack/cratestack/issues/1446); `HAVING` and SQLite from [cratestack#1539](https://github.com/cratestack/cratestack/pull/1539), the second slice; server-side Rust)*
`.aggregate()` on its own returns one scalar per round trip with no `GROUP BY`. For one typed
row per group, chain `.group_by([..])` and `.select([..])`, then run it into any type that
implements `sqlx::FromRow<PgRow>`. Unlike a [`query` block](./declarative-query) or raw SQL, it
applies `@@allow(read)` and the soft-delete scope to the rows before grouping (the same `WHERE`
as `find_many` and `count`), and `.run_in_tx` joins the caller's transaction and snapshot.

```rust
use cratestack::agg;
use cratestack_schema::job;

let rows: Vec<Census> = db
    .job()
    .bind(ctx)
    .aggregate()
    .group_by([job::kind()])
    .select([
        agg::count_all(),
        agg::min(job::dueAt()),
        agg::count_all().filter(job::dueAt().lt(20)).alias("overdue"),
    ])
    .run_in_tx(&mut tx) // or .run::<Census>() on the pool
    .await?;
```

`Census` has the fields `kind`, `count`, `min_due_at` and `overdue`: the output columns are the
group columns plus each aggregate's alias. It needs a hand-written or derived
`sqlx::FromRow<PgRow>` impl; there are no schema-declared row types yet.

| Function | SQL | Default alias |
| --- | --- | --- |
| `agg::count_all()` | `COUNT(*)` | `count` |
| `agg::count(col)` | `COUNT(col)` (non-null values) | `count_<col>` |
| `agg::sum(col)` | `SUM(col)` | `sum_<col>` |
| `agg::avg(col)` | `AVG(col)` | `avg_<col>` |
| `agg::min(col)` | `MIN(col)` | `min_<col>` |
| `agg::max(col)` | `MAX(col)` | `max_<col>` |

Each aggregate takes:

- `.filter(filter)` (or `.filter_expr(expr)`): `AGG(..) FILTER (WHERE ..)`, ANDed when repeated.
  Each aggregate in the row carries its own filter; the read policy still applies to every row
  first.
- `.alias("name")`: overrides the output column name (a `&'static str`).
- `.as_text()`: casts the result to `::text`. Postgres returns `NUMERIC` for `SUM(bigint)`; with
  `.as_text()` decode it as `Option<WideInt>` (a tuple struct over `i128`, exported from
  `cratestack`; `Option` because a sum over no rows is `NULL`), so a sum above `i64::MAX` stays
  exact.

On the builder, `.where_(..)`, `.where_expr(..)`, `.where_any(..)` and `.where_optional(..)`
narrow the rows before grouping, and `.preview_scoped_sql()` returns the exact SQL without
running it. Without `.bind(ctx)`, the same builder takes the context at the end: `.run::<T>(&ctx)`,
`.run_in_tx::<T>(&mut tx, &ctx)` and `.preview_scoped_sql(&ctx)`.

- Groups come back ordered by the group columns. An empty `.group_by([])` groups the whole
  table into one row.
- An empty `.select([..])`, or an output name used twice (give one an `.alias(..)`), is a
  `Validation` error.
- Group columns are plain columns, not expressions: for those, use a
  [`query` block](./declarative-query).
- No REST route, RPC procedure or generated client equivalent yet: the rest of #1446 is open.

### Keep only some groups: `HAVING`

*(Unreleased on main, [cratestack#1539](https://github.com/cratestack/cratestack/pull/1539).)*
`.having(cond)` keeps the groups whose aggregate satisfies `cond`. Build the condition from the
same `agg::*` expressions as the select list, then compare it: `.eq`, `.ne`, `.lt`, `.lte`,
`.gt`, `.gte`. The aggregate in a condition need not be one you select.

```rust
use cratestack::{HavingExpr, agg};

// Kinds with more than one job, whose earliest due date is 30 or later:
let rows: Vec<(String, i64)> = db
    .job()
    .bind(ctx)
    .aggregate()
    .group_by([job::kind()])
    .select([agg::count_all()])
    .having(agg::count_all().gt(1))
    .having(agg::min(job::dueAt()).gte(30)) // a repeated .having(..) is ANDed
    .run()
    .await?;

// OR, or a nested group, with HavingExpr:
let either = HavingExpr::any([agg::count_all().gt(1), agg::min(job::dueAt()).eq(30)]);
```

- `HavingExpr::all([..])` is AND and `HavingExpr::any([..])` is OR. A `.filter(..)` on the
  aggregate carries over: `agg::count_all().filter(job::dueAt().lt(20)).eq(1)` renders
  `COUNT(*) FILTER (WHERE ..) = $n`.
- The compared value is always a bind parameter, never interpolated into the SQL.
- `HAVING` runs after the read policy and the soft-delete scope have restricted the rows, so a
  group is judged only on rows the caller may read: a count never includes a hidden or
  tombstoned row.
- `HAVING` works with an empty `.group_by([])` too (the one whole-table row is kept or dropped).

Source and tests: `crates/cratestack-sqlx/src/query/read/aggregate_having.rs`;
`crates/cratestack-pg/tests/grouped_aggregates.rs`.

### On SQLite (`cratestack-rusqlite`)

*(Unreleased on main, [cratestack#1539](https://github.com/cratestack/cratestack/pull/1539).)*
The embedded backend has the same builder: `aggregate().group_by(..).select(..).having(..)` with
`agg::*`, `.filter(..)`, `.alias(..)`, and `HavingExpr`, all exported by `cratestack-rusqlite`
(also reachable as `cratestack_sqlite::rusqlite_backend`). The differences:

```rust
use cratestack_rusqlite::{FromRusqliteRow, ModelDelegate, agg};

let rows: Vec<Census> = delegate
    .aggregate()
    .group_by(["kind"])                       // column names, not FieldRefs
    .select([agg::count_all(), agg::count_all().filter(due().lt(20i64)).alias("overdue")])
    .having(agg::count_all().gt(1i64))
    .run()?;                                  // or .run_in_tx(&conn) on the caller's connection
```

- It is synchronous: `.run::<T>()` and `.run_in_tx::<T>(&conn)` take no `.await`. `T` implements
  `FromRusqliteRow`, not `sqlx::FromRow`.
- Group columns and `agg::sum("amount")` style aggregates take a column name as well as a
  `FieldRef`; filters inside `.filter(..)` are ordinary `FieldRef` filters.
- There is no read policy in the embedded layer, so only the soft-delete scope applies before
  grouping.
- There is no `.as_text()` or `WideInt`: a SQLite `SUM` comes back as `i64` (or `f64`).
- An empty `.select`, or a duplicate output name, is a `Validation` error here too.

Test: `crates/cratestack-rusqlite/tests/grouped_aggregates.rs`.

**Still open on #1446:** grouping by expressions, REST/RPC exposure with every generated client,
and schema-declared row types.

## Latest row per parent, `DISTINCT ON` and tuple keysets

*(unreleased on main, [cratestack#1537](https://github.com/cratestack/cratestack/pull/1537), first slice of [#1447](https://github.com/cratestack/cratestack/issues/1447); Postgres only, server-side Rust)*
"The latest transition per subject" and a keyset page over a composite key used to need raw SQL,
which skips `@@allow(read)`. These shapes are chained on `db.<model>().find_many()` (and on
`.bind(ctx).find_many()`). They apply the read policy and the soft-delete scope, and
`.run_in_tx(&mut tx)` runs them on the caller's transaction and snapshot. The first call of
`latest_per`, `distinct_on` or `after_tuple` switches the builder to a `ShapedFindMany`
(`ScopedShapedFindMany` after `.bind(ctx)`); `.shaped()` makes that switch explicitly.

```rust
use cratestack_schema::shape_transition as t;

// The newest row per subject, among the rows the caller may read.
let latest = db
    .shape_transition()
    .bind(ctx)
    .find_many()
    .latest_per(t::subjectId(), t::seq())
    .run_in_tx(&mut tx)
    .await?;

// Subjects whose latest transition is still pending.
let pending = db
    .shape_transition()
    .bind(ctx)
    .find_many()
    .latest_per(t::subjectId(), t::seq())
    .where_latest(t::status().eq("pending").into())
    .run_in_tx(&mut tx)
    .await?;
```

| Method | Meaning |
| --- | --- |
| `.latest_per(parent_col, by_col)` | the newest row per `parent_col`: the largest `by_col`, ties broken by the primary key, descending |
| `.distinct_on([cols])` | Postgres `DISTINCT ON (cols)`: one row per distinct tuple of `cols`, the first by `.order_by(..)`; rows come back ordered by `cols` |
| `.where_latest(filter)` | a `FilterExpr` over the **picked** rows (needs `latest_per` or `distinct_on` first), by wrapping the select in a subquery aliased as the table |
| `.after_tuple([cols], [values], direction)` | one row-value bound `(a, b) > ($1, $2)` for `SortDirection::Asc`, `<` for `Desc` |

- **Policy first.** The read policy and the soft-delete scope sit in the `WHERE`, which Postgres
  evaluates before `DISTINCT ON`, so the winner is the newest row the caller may read. A hidden
  or soft-deleted newer row never shadows it.
- **`where_` and `where_latest` are different.** A plain `.where_(..)` decides which rows
  compete; `.where_latest(..)` filters the winners afterwards.
- **`.after_tuple(..)`** takes column names (`t::stamp().column_name()`) and `SqlValue`s
  (`value.into_sql_value()`). Without an `.order_by(..)` the rows are ordered by the columns in
  `direction`. It walks a composite index; page by passing the last row's values back in. The
  number of values must equal the number of columns, and a value cannot be `NULL`: both are
  `Validation` errors, because a row comparison treats `NULL` as unknown.
- `.order_by(..)`, `.limit(n)` and `.offset(n)` are on the shaped builder, as are `.where_(..)`
  and `.where_expr(..)`. `.preview_scoped_sql()` returns the statement without running it.
- **No row locks.** A `.for_update()` / `.lock(..)` set before the switch is refused when the
  read is built or run (`BadRequest`).
- **Already available, not new.** The anti-join is `FilterExpr::relation_none(..)` (`NOT EXISTS`,
  with the related model's read scope) and `= ANY(array)` is `FieldRef::in_(..)`. *(Unreleased on main
  (after 0.24.0), [cratestack#1564](https://github.com/cratestack/cratestack/pull/1564).)* Postgres tests now cover both: `relation_none` applies the related
  model's read scope and soft delete (`crates/cratestack-pg/tests/relation_none_scope.rs`), and
  `entry_id` bounds prune partitions in `latest_per` and `where_latest`, checked with `EXPLAIN`
  (`partition_pruning.rs`: the bounded read scans only the matching partition, an unbounded control scans all).
- **Not implemented yet:** the parent-joined form (`deposit.find_many().latest_child(..)`
  returning parents), REST, RPC and generated-client exposure, and the
  embedded SQLite backend (no `DISTINCT ON`). The rest of #1447 is open. `COLLATE "C"` ordering
  is [below](#ordering-with-a-fixed-collation).

## Null-safe equality

*(unreleased on main, [cratestack#1535](https://github.com/cratestack/cratestack/pull/1535), refs [#1450](https://github.com/cratestack/cratestack/issues/1450); Postgres and SQLite)*
`col = NULL` is never true, so `field.eq(NULL)` matches nothing. `field.is_not_distinct_from(value)`
renders `col IS NOT DISTINCT FROM $n` (SQLite: `col IS ?`), so a null value matches a null column.
It is a new `FilterOp::IsNotDistinctFrom`, also evaluated by the in-memory filter. A typed null
is `SqlValue::NullString`, `SqlValue::NullInt` and so on; `IntoSqlValue` is implemented for
`SqlValue` so it can be the filter value.

```rust
use cratestack::SqlValue;

// matches the rows whose `note` is NULL; `item::note().eq(SqlValue::NullString)` matches none
let filter = item::note().is_not_distinct_from(SqlValue::NullString);
```

For a whole-row match, `FilterExpr::row_not_distinct_from(values)` takes an iterator of
`SqlColumnValue { column, value }` (an input's `sql_values()` fits) and ANDs one
`IS NOT DISTINCT FROM` per column; the bulk writes below expose it as
`.where_row_not_distinct_from(values)`. `.where_expr(FilterExpr::row_not_distinct_from(..))`
also works on `find_many`.

### On `find_unique` and `find_many`

*(Unreleased on main (after 0.24.0), [cratestack#1564](https://github.com/cratestack/cratestack/pull/1564), refs [#1450](https://github.com/cratestack/cratestack/issues/1450) and [#1447](https://github.com/cratestack/cratestack/issues/1447).)*
`find_unique(id)` and `find_many()`, and their `.bind(ctx)` forms, take the same whole-row match:

```rust
// Is the row with id 1 exactly this? A NULL in `values` matches a NULL column.
let exact = db
    .row_match()
    .bind(ctx)
    .find_unique(1)
    .where_row_not_distinct_from(values) // Vec<SqlColumnValue>
    .run()
    .await?; // None when the row exists but differs
```

- **`find_unique` also gets `.where_(filter)` and `.where_expr(filter_expr)`**, `AND`ed with the primary key. A row
  that has the id but fails the filter reads as `None`, the same as a missing row.
- **The read policy and the soft-delete scope still apply.** The filters are `AND`ed with them, never instead: an exact
  match on a row the caller may not read is `None`, as it was without the filter. The filters carry through `.select(..)`.
- **Where it is.** These are the `cratestack-sqlx` read builders that `cratestack-pg` re-exports, server-side Rust.
  The projected `find_many` (`.select(..)`) has no `where_row_not_distinct_from` method:
  `.where_expr(FilterExpr::row_not_distinct_from(..))` does the same there. The embedded SQLite delegates
  (`cratestack-rusqlite`) have `.where_expr(..)` and no `where_row_not_distinct_from` method.
- **Not on the wire.** No request parameter reaches these methods, so REST, RPC and the generated clients are unchanged.

Tests: `crates/cratestack-pg/tests/read_row_match.rs` (a null-safe match on `find_unique` and `find_many`, a miss, and
the read policy not bypassed by an exact match).

## Ordering with a fixed collation

*(Unreleased on main (after 0.24.0), [cratestack#1564](https://github.com/cratestack/cratestack/pull/1564), refs [#1447](https://github.com/cratestack/cratestack/issues/1447).)*
A text sort follows the database's locale, so the same query can order differently on two servers. A keyset page or
a stable export wants byte order. `OrderClause::collate(Collation::C)` asks for it:

```rust
use cratestack::Collation;

let rows = db
    .row_match()
    .bind(ctx)
    .find_many()
    .order_by(row_match::label().asc().collate(Collation::C)) // ORDER BY label COLLATE "C" ASC
    .run()
    .await?;
```

- **Postgres** renders `col COLLATE "C" ASC`; the **embedded SQLite backend** renders `col COLLATE BINARY ASC`, the same byte
  order. `Collation` is re-exported by `cratestack-pg`, `cratestack-sqlx` and `cratestack-sqlite`.
- **A closed enum.** `Collation::C` is the only value, so no collation name is ever caller text and nothing reaches
  the SQL from a request. The wire `orderBy` is converted by `to_order_clause`, which never sets one, so REST, RPC and
  the generated clients cannot ask for a collation.
- **Where it applies.** Column and relation-scalar sort keys. A distance (vector) sort key has no text key and ignores it.
- **For code that builds an `OrderClause` by struct literal:** the type gained a public `collation: Option<Collation>`
  field, so add `collation: None`. `FieldRef::asc()` / `desc()` and `OrderClause::column(..)` set it for you.

Test: `crates/cratestack-pg/tests/read_row_match.rs` (`COLLATE "C"` ordering against a column's own collation; it skips that
comparison when the test database lacks the ICU collation `und-x-icu`).

## List fields: `any_of` and `has`

*(unreleased on main, after 0.24.0, [cratestack#1569](https://github.com/cratestack/cratestack/pull/1569), refs [#1448](https://github.com/cratestack/cratestack/issues/1448) and [#1450](https://github.com/cratestack/cratestack/issues/1450); Postgres, server-side Rust and REST/RPC)*
With a [list field](../reference/scalars#list-fields-postgres-arrays) in the
schema (`tags String[]`), two filters work with arrays:

```rust
// scalar column IN a list, as one array bind: id = ANY($1)
db.ar_row().find_many().where_(ar_row::id().any_of([1_i64, 3, 99]));

// the list column contains an element: $1 = ANY(tags)
db.ar_row().find_many().where_(ar_row::tags().has("t2"));
```

- **`FieldRef::any_of(values)`** renders `col = ANY($1)` with a single array
  bind, for any scalar column (`uuid[]`, `bigint[]` and `text[]` binds
  included). An empty list matches no row.
- **`FieldRef<M, Vec<T>>::has(element)`** renders `$1 = ANY(col)`, true when
  the list column holds the element.
- **REST and RPC:** `?<field>__has=x`, for example `?tags__has=b` or
  `?refs__has=<uuid>`. It is reachable through the query only: the typed
  `where` of the Rust, TypeScript and Dart clients has no `has`, and omits
  list fields altogether.
- **SQLite:** list fields are refused on a `sqlite` datasource. If `any_of`
  is used through `where_` on the SQLite builders it fails with the binder's
  error rather than running.

To change a list in a bulk write, see `array_append` and `array_cat` in the
next section.

## Bulk writes: set expressions and bounded batches

*(unreleased on main, [cratestack#1535](https://github.com/cratestack/cratestack/pull/1535), refs [#1450](https://github.com/cratestack/cratestack/issues/1450); Postgres, server-side Rust)*
`update_many()` and `delete_many()` keep the write policy, the soft-delete scope, `@version`,
`@@audit` and `@@emit` they already apply. Three things are new, on the `cratestack-sqlx`
builders that `cratestack-pg` re-exports:

```rust
use cratestack::ValueExpr;

// attempts = attempts + 1, score = greatest(score, 15), for ids 1..3
let summary = db
    .item()
    .update_many()
    .where_(item::id().in_([1_i64, 2, 3]))
    .set_expr(item::attempts(), item::attempts() + 1)
    .set_expr(
        item::score(),
        ValueExpr::greatest([ValueExpr::column(item::score()), ValueExpr::bind(15_i64)]),
    )
    .run(&ctx)
    .await?; // BatchSummary { total, ok, .. }

// delete the 500 oldest rows
db.item()
    .delete_many()
    .where_(item::score().gt(0_i64))
    .order_by(item::id().asc())
    .limit(500)
    .run(&ctx)
    .await?;
```

- **`.set_expr(column, expr)`** sets a column from an expression over the row's own columns.
  Repeat it for more columns, or combine it with `.set(input)` for plain values. `expr` is a
  `ValueExpr`: `item::attempts() + 1`, `item::attempts() - n`, `ValueExpr::greatest([..])`,
  `::least([..])`, `::coalesce([..])`, `::array_append(array, element)` and
  `::array_cat(array, other)`; `ValueExpr::column(field)`
  and `ValueExpr::bind(value)` are the leaves. Every literal is a bind. The right-hand side
  reads the pre-update row, a column set twice is refused, and `@version` still bumps.
  `array_append` binds a scalar element; `array_cat` renders `array_cat(col, $1)` and binds `other`
  as an array (a `Vec`). Both are Postgres only and work on a
  [list field](../reference/scalars#list-fields-postgres-arrays).
- **`.order_by(..)` and `.limit(n)`** bound the batch on both builders, rendered as
  `WHERE pk IN (SELECT pk FROM t WHERE <filters> AND <policy> ORDER BY .. LIMIT n)`. An ordering
  without a limit, or `n < 1`, is a `Validation` error; a filter is still required. Add a unique
  tiebreaker (the primary key) for a total order. The subselect takes **no row locks**, so two
  concurrent bounded writers can pick the same rows: use [`claim()`](./transaction-isolation#claiming-a-batch-claim)
  when workers must not overlap.
- **`.where_row_not_distinct_from(values)`** is the null-safe whole-row filter above.
- Not implemented yet: `set_expr`, `.order_by` and `.limit` on the SQLite delegates (only the
  null-safe filter op is there), and a REST, RPC or generated-client form of the bulk writes. These are Rust builders with no generated surface.

## Generated clients

Rust (the same generated types the server uses — `include_client_schema!`
generates the identical `<Model>Where`/`<Model>SortField`/
`<Model>OrderByClause`/`<Model>FindManyInput` structs, just without the
DB-backed `build_<model>_query_from_find_many` function, which needs a
live `Cratestack` handle a pure HTTP client doesn't have):

```rust
let results = client
    .procedures()
    .search_posts(
        &cratestack_schema::procedures::search_posts::Args {
            query: cratestack_schema::PostFindManyInput {
                r#where: Some(cratestack_schema::PostWhere {
                    published: Some(cratestack::FieldFilterInput {
                        eq: Some(true),
                        ..Default::default()
                    }),
                    ..Default::default()
                }),
                order_by: Some(vec![cratestack_schema::PostOrderByClause {
                    field: cratestack_schema::PostSortField::Title,
                    direction: cratestack::SortDirection::Asc,
                }]),
            },
        },
        &[],
    )
    .await?;
```

TypeScript — per-model `PostWhere`/`PostFindMany` interfaces, backed by
shared `StringFilter`/`NumberFilter`/`BooleanFilter`/`UuidFilter`/
`DateTimeFilter`/`DecimalFilter` interfaces (themselves built on shared
`EqualityFilter<V>`/`ComparableFilter<V>` base shapes) — hardcoded once
per package, the same way `Page`/`PageInfo`/`PageInput` are:

```ts
const results = await client.procedures.searchPosts({
  query: {
    where: { published: { eq: true } },
    orderBy: [{ field: "title", direction: "asc" }],
  },
});
```

Dart (default and `riverpod` presets both emit the same per-model
`PostWhere`/`PostSortField`/`PostOrderByClause`/`PostFindMany` classes;
under `riverpod`, every one of them — plus the shared filter classes —
is `@MappableClass()`-annotated, so a `PostFindMany` passed as a
`@riverpod` family-provider argument gets real structural equality
instead of comparing by identity):

```dart
final results = await client.procedures.searchPosts(
  const SearchPostsArgs(
    query: PostFindMany(
      where: PostWhere(published: BooleanFilter(eq: true)),
      orderBy: [PostOrderByClause(field: PostSortField.title, direction: SortDirection.asc)],
    ),
  ),
);
```

## What this is not

1. **not relation-aware** — `PostWhere` only covers `Post`'s own scalar
   fields. Filtering by a related model's field (`author.name`) isn't
   supported; build that inside your procedure's own logic instead.
2. **not `.select`/`.include`** — `FindMany<Model>` covers `where`/
   `orderBy` only. Typed field-selection/relation-inclusion builders for
   procedure arguments are a documented future direction, not
   implemented today.
3. **not a replacement for the REST list route's `?where=`/`?sort=`** —
   that untyped string grammar still exists, unchanged, for plain CRUD
   list routes. `FindMany<Model>` is specifically for procedures that
   want the same capability as a typed argument.
4. **not free of the same validation the list route already runs** — a
   filter that references a field the list route refuses (a `@server_only`
   field, since 0.13.0) simply isn't representable: `<Model>Where` and
   `<Model>SortField` have no member for it, so there's nothing to reject at
   runtime.

## Read Next

1. [Pagination](./pagination) — `PageInput`/`Page<T>` (and the keyset siblings `CursorPageInput`/`CursorPage<T>`, since 0.19.4), the argument/return-type pair `FindMany<Model>` composes with
2. [RPC Transport](./rpc-transport) — the request/response envelope `FindMany<Model>` arguments travel in over RPC
3. [TypeScript Client Generation](./typescript-client-generation) and [Dart Client Generation](./dart-client-generation) — full per-language client codegen coverage
