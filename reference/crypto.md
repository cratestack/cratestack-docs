---
title: Crypto Provider
description: Selecting the rustls crypto backend, sqlx's TLS backend (`tls-ring` or `tls-aws-lc-rs`), and the current (non-functional) state of the FIPS option.
---

# Crypto Provider

Rustls supports multiple cryptographic backends. CrateStack exposes a
`crypto-aws-lc-rs` feature flag on `cratestack-pg`, but today that flag is
reserved and non-functional — see below before reaching for it.

## Default backend

This workspace currently ships against `ring`. Getting there took a
deliberate workaround, not a default: `reqwest`'s own `rustls` feature
unconditionally selects **`aws-lc-rs`** as the TLS crypto provider
(`reqwest`'s `Cargo.toml` defines it as `["__rustls-aws-lc-rs",
"dep:rustls-platform-verifier", "__rustls"]`), and because
`cratestack-pg` depends on `cratestack-client-rust` unconditionally,
that choice would otherwise reach every workspace that depends on
`cratestack` at all. `aws-lc-rs` needs a cross C toolchain, which broke
`*-unknown-linux-musl`/`scratch` container builds downstream and
tripped an uncarved `cargo-deny` ban (cratestack#440). The workspace
opts out of that default by depending on `reqwest`'s `rustls-no-provider`
feature instead (same `rustls`-backed stack, minus the forced provider
selection) and explicitly installing `ring` itself via
`rustls::crypto::ring::default_provider().install_default()` at the
handful of call sites that construct a `reqwest::Client`. This is fine
for:

1. development and CI
2. internal services that don't terminate TLS themselves
3. consumer-facing services in jurisdictions with no FIPS requirement

## sqlx's TLS backend: `tls-ring` or `tls-aws-lc-rs`

*(unreleased, [cratestack#334](https://github.com/cratestack/cratestack/issues/334))*
`cratestack-sqlx` used to choose `ring` for sqlx's Postgres TLS in the
workspace's own `sqlx-core` entry, so no consumer could take it away. It is
now a choice, made with one of two Cargo features:

| Feature | sqlx connects through | Default |
| --- | --- | --- |
| `tls-ring` | rustls with `ring` | yes |
| `tls-aws-lc-rs` | rustls with `aws-lc-rs` | no |

`cratestack-pg`, `cratestack-service` and `cratestack-outbox` forward both,
with `tls-ring` on by default, so a build with default features is unchanged.
To run sqlx on `aws-lc-rs` (the provider rustls itself defaults to), turn the
default off and name it:

```toml
[dependencies]
cratestack = { package = "cratestack-pg", version = "...", default-features = false, features = [
    "postgres", "decimal-rust-decimal", "codec-json", "tls-aws-lc-rs",
] }
```

Keep these rules in mind:

1. **One of the two must be on** whenever `cratestack-sqlx` is in the build.
   With `default-features = false` and neither named, `cratestack-sqlx`
   refuses to compile. sqlx without TLS still connects: `sslmode=prefer`,
   the default, falls back to plain text. The error is there to prevent that
   silent downgrade.
2. **Both on compiles.** Cargo features add up across a graph, so another
   dependency may turn `tls-ring` on next to yours. sqlx then uses `ring`.
3. **With `tls-aws-lc-rs` alone, `ring` is not in `cratestack-sqlx`'s
   graph.** CrateStack's CI checks this. Through `cratestack-pg`,
   `cratestack-client-rust` still links `ring` for its fallback provider
   ([below](#fips-validated-backend-not-yet-functional)).
4. **Without `postgres`** (`cratestack-sqlx` absent), both features change
   nothing.

## FIPS-validated backend: not yet functional

`crypto-aws-lc-rs` (on `cratestack-pg`) is a **reserved, non-functional**
feature flag. Enabling it does not switch anything to a FIPS-validated
provider — it now triggers a hard `compile_error!` at build time (see
[cratestack#334](https://github.com/cratestack/cratestack/issues/334)):

```toml
[dependencies]
cratestack = { version = "...", features = ["crypto-aws-lc-rs"] }
```

```text
error: cratestack-pg's `crypto-aws-lc-rs` feature does not install a
FIPS-validated crypto provider yet — see install_fips_crypto_provider's
doc comment and https://github.com/cratestack/cratestack/issues/334.
Do not enable this feature.
```

This isn't a smaller bug that will be patched independently — `aws-lc-rs`
isn't a FIPS-validated module in any feature of `cratestack-pg` today, and
`cratestack-client-rust` hard-selects `ring` at compile time regardless of
this flag. Cargo features are purely additive, so flipping
`crypto-aws-lc-rs` on cannot subtract `ring` from the build — there is no
way, today, for this flag to actually change the TLS backend. Making it real
requires the TLS backend to become a genuine choice in both `cratestack-sqlx`
and `cratestack-client-rust` first. `cratestack-sqlx`'s half has landed
([above](#sqlxs-tls-backend-tls-ring-or-tls-aws-lc-rs), unreleased); the
client's is tracked in the issue above and has not.

Previously, enabling the feature silently returned `Ok(())` from
`install_fips_crypto_provider()` without installing any provider — a
service that checked for `Ok` got an affirmative result while still
running on the non-FIPS `ring` backend. The `compile_error!` exists
specifically to make that false assurance impossible going forward: until
the backend-selection work lands, failing loudly at compile time beats
lying about what was installed.

`cratestack::install_fips_crypto_provider()` (available when a consumer
renames the `cratestack-pg` package to `cratestack`, as is conventional)
only exists on `cratestack-pg` — it is not part of `cratestack-api` or
`cratestack-sqlite`.

Without the feature flag (the unchanged, still-functional branch), the
function returns
`CratestackError::Internal("cratestack was not compiled with \`crypto-aws-lc-rs\` feature; FIPS-validated crypto provider is unavailable")`.

```rust
fn main() -> Result<(), Box<dyn std::error::Error>> {
    cratestack::install_fips_crypto_provider()?;
    // ... build pool, router, etc.
    Ok(())
}
```

Calling this today — with or without the feature — never yields a working
FIPS-validated provider: without the feature it returns the `CratestackError`
above, and with the feature it fails to compile.

## What this is not

1. **Not a working FIPS mode today.** Even once the backend-selection work
   above lands, selecting the feature would only let you compile a binary
   that uses the validated module — it wouldn't make the binary
   "FIPS-certified." That requires the vendor's validated binary and
   your organisation's accreditation process.
2. **Not a kernel-level toggle.** Even in a future working state, the
   feature would only affect rustls's crypto provider. Other TLS-using
   crates in the dependency graph (PostgreSQL drivers, HTTP clients) need
   their own selection.
3. **Not a database TLS configuration.** SQLx's PostgreSQL TLS is
   configured through the connection string (`sslmode`, `sslrootcert`) and
   its backend through `tls-ring` or `tls-aws-lc-rs`
   ([above](#sqlxs-tls-backend-tls-ring-or-tls-aws-lc-rs)).

## Read Next

1. [Banking readiness](../overview/banking-readiness) — the broader context for when FIPS matters in this stack
