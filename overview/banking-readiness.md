---
title: Banking Readiness
description: Verified summary of the banking-grade primitives shipped on the `feat/banking-readiness` track.
---

# Banking Readiness

CrateStack ships a coherent set of primitives that regulated workloads ask for
out of the box. The set is opt-in — adding `@@audit` to a model, or wrapping
the router in `IdempotencyLayer`, costs nothing for services that don't need
the guarantees.

## What's In

The current banking-grade slice covers:

1. duplicate-execution protection via `IdempotencyLayer` backed by `SqlxIdempotencyStore` (Postgres) or `RedisIdempotencyStore` (Redis)
2. optimistic concurrency via `@version` + `If-Match` / `ETag` round-tripping
3. transactional audit log via `@@audit` + `cratestack_audit` + pluggable `AuditSink`
4. explicit transaction isolation via `run_in_isolated_tx`. The `@isolation` procedure attribute is **enforced since 0.14.1**: in every release through 0.14.0 it is validated and then ignored, so a declared-serializable procedure runs at `READ COMMITTED` ([GHSA-r67q-4qqq-g9gm](https://github.com/cratestack/cratestack/blob/main/CHANGELOG.md), see [Transaction isolation](../guides/transaction-isolation#procedure-level-isolation))
5. per-principal rate limiting via `RateLimitLayer` + `InMemoryRateLimitStore` (single-replica) or `RedisRateLimitStore` (multi-replica, via `cratestack-redis`)
6. soft-delete via `@@soft_delete`, which since 0.13.0 also hides tombstoned rows from relation filters and relation sorts on the server role
7. forward-only migrations via `Migration` + `apply_pending` with checksum drift detection
8. runtime validators (`@length`, `@range`, `@email`, `@regex`, `@uri`, `@iso4217`) with PII-safe error messages
9. Decimal scalar with a choice of two implemented backends — `rust_decimal` (default, fixed-precision) or `bigdecimal` (arbitrary precision) — additive as of 0.8.0, so different dependents in the same build can each pick their own; see [Scalars](../reference/scalars#backend-selection)

## What's Not

The track stops short of:

1. zero-downtime migration generation from schema diffs
2. cluster-wide idempotency replication (the chosen store — Postgres primary or Redis primary — is the single source of truth; multi-region active-active needs a coordinated store plugged into the trait)
3. signed audit chains / immutable WORM storage
4. field-level read masking or write blocking — model-level only
5. an HSM-backed signing or key-management abstraction
6. a working FIPS-validated crypto provider — `cratestack-pg`'s `crypto-aws-lc-rs` Cargo feature is reserved but **not implemented**: enabling it is a hard `compile_error!`, not a working FIPS mode, pending the TLS backend becoming a genuine per-crate choice across `cratestack-sqlx`/`cratestack-client-rust` (`cratestack-sqlx`'s is one since its `tls-ring`/`tls-aws-lc-rs` features, unreleased; `cratestack-client-rust` still hard-selects the non-FIPS `ring` backend); see [issue #334](https://github.com/cratestack/cratestack/issues/334)

## Adoption Order

Banks typically adopt these in the order risk dictates. A realistic path:

1. start with `@@audit` on every mutating model — gets you the forensic trail before anything else
2. add `@version` to balances, ledger entries, transfers — protects against lost updates
3. wrap mutating routes with `IdempotencyLayer` — protects against duplicate execution under client retries
4. run transfer/settlement procedures at `SERIALIZABLE` — closes the read-write skew window. On 0.14.0 and earlier, wrap the body in `run_in_isolated_tx` yourself: `@isolation("serializable")` has no effect there. From 0.14.1, declare `@isolation("serializable")` and drop the wrapper
5. add `RateLimitLayer` per principal — caps abuse without code changes per route
6. switch hard delete to `@@soft_delete` where retention rules require it

Each step is independent and can be reviewed in isolation. A FIPS-validated crypto provider would be a natural seventh step once production keys move into a validated module, but `cratestack-pg`'s `crypto-aws-lc-rs` feature isn't a working FIPS mode yet — see "What's Not" above.

## Read Next

1. [Idempotency](../guides/idempotency) for the duplicate-execution guarantee
2. [Optimistic locking](../guides/optimistic-locking) for `@version` + ETag flow
3. [Audit log](../guides/audit-log) for `@@audit` and the transactional outbox
4. [Transaction isolation](../guides/transaction-isolation) for `run_in_isolated_tx`, the retry policy, and `@isolation` enforcement (since 0.14.1)
5. [Rate limiting](../guides/rate-limiting) for the per-principal token bucket
6. [Soft delete](../guides/soft-delete) for `@@soft_delete` semantics
7. [Migrations](../guides/migrations) for the forward-only runner
8. [Validators](../guides/validators) for `@length`, `@range`, `@email`, `@regex`, `@uri`, `@iso4217`
9. [Field attributes](../reference/field-attributes) for `@readonly`, `@server_only`, `@pii`, `@sensitive`, `@version`
10. [Scalars](../reference/scalars) for the Decimal backend selection
11. [Crypto](../reference/crypto) for the FIPS provider toggle
