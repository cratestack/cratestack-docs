---
title: Offline-First with Embedded SQLite
description: Run the same .cstack schema embedded through cratestack-rusqlite — native sync on mobile/desktop, async OPFS-backed on browser via wasm32-unknown-unknown.
---

# Offline-First with Embedded SQLite

CrateStack's embedded backend, `cratestack-sqlite` (backed by the `cratestack-rusqlite` implementation crate), runs the same `.cstack` schemas you use on the server against a local SQLite database. Since 0.3.0 it ships from **one source** to three deployment targets:

- **Native mobile** (iOS, Android via FFI / `flutter_rust_bridge`)
- **Native desktop** (Windows, macOS, Linux)
- **Browser** via `wasm32-unknown-unknown` with **OPFS-backed persistence**

The same `RusqliteRuntime`, the same delegate API, the same `.cstack` schema — only the FFI backend swaps per target (`libsqlite3-sys` on native, `sqlite-wasm-rs` on wasm32). This is handled transparently by `rusqlite 0.41` (since 0.19.3; 0.40 before).

::: warning Pinning your own `rusqlite` (since 0.19.3)
CrateStack 0.19.3 moves to `rusqlite` 0.41.1 (`libsqlite3-sys` 0.39.1, bundled SQLite 3.54.1), which fixes RUSTSEC-2026-0459: SQLite before 3.54.0 could return uninitialized memory when a database is opened next to a `-wal` file with a different page size. If your crate depends on `rusqlite` directly, move it to 0.41 as well, or Cargo resolves two `libsqlite3-sys` versions that both declare `links = "sqlite3"` and the build fails.
:::

::: info
The architecture is **"Rust as real frontend, UI as UI-only"**: Rust owns state, persistence, and business logic on the device or in the browser tab; the UI (Flutter, React, Solid…) talks to Rust over FFI or `wasm-bindgen`. The same `.cstack` schema definition compiles to both the server (Postgres via `cratestack-pg`) and the embedded target (SQLite via `cratestack-sqlite`, implemented on top of `cratestack-rusqlite`).
:::

## What Changes Per Target

| Aspect                 | Server (`cratestack-pg`)           | Embedded native (`cratestack-sqlite`)     | Embedded browser (`cratestack-sqlite`, wasm32)   |
| ---                    | ---                                | ---                                       | ---                                              |
| API style              | `async`, tokio                     | **sync**, no tokio                        | **sync** SQL ops, with one **`async`** init step |
| Storage handle         | `sqlx::PgPool`                     | `rusqlite::Connection` behind a `Mutex`   | `rusqlite::Connection` behind a `Mutex`          |
| Persistence            | server-managed Postgres            | bundled SQLite to a file on disk          | **OPFS** (Origin Private File System) via SAH pool |
| Build prereq           | `cargo build`                      | `cargo build`                             | `cargo build --target wasm32-unknown-unknown` + wasm-capable clang (`brew install llvm`) |
| Worker requirement     | n/a                                | n/a                                       | **Dedicated Worker only** (OPFS `SyncAccessHandle` is worker-only) |
| Policy enforcement     | full — rendered into `WHERE`       | **none** — client is single-user          | **none** — client is untrusted                   |
| `RETURNING` on writes  | yes                                | yes (SQLite ≥ 3.35)                       | yes                                              |
| `Decimal` round-trip   | exact                              | exact (canonical TEXT)                    | exact (canonical TEXT)                           |

The shared dialect-agnostic primitives (filter AST, order AST, value types, `ModelDescriptor`) live in `cratestack-sql` — all backends consume them.

## Add the Dependency

The bare `cratestack` crate on crates.io is a documentation-only landing page with no exports — it does **not** provide `RusqliteRuntime`, DDL helpers, or anything else you need. The schema macros hardcode `::cratestack::*` paths in their generated code, so embedded consumers must rename the `cratestack-sqlite` facade crate to `cratestack` via Cargo's `package =` field. Depend on all of the following:

```toml
[dependencies]
cratestack = { package = "cratestack-sqlite", version = "0.14", features = ["decimal-rust-decimal"] }
cratestack-macros = "0.14"
cratestack-rusqlite = "0.14"
serde = { version = "1", features = ["derive"] }
# Used by the examples below to build a `Uuid` id and a `DateTime` timestamp.
uuid = { version = "1", features = ["v4"] }
chrono = "0.4"
```

The `0.14` requirements float across the whole `0.14.x` line rather than pinning a patch — every
cratestack crate is released in lockstep off one workspace version, so mixing patch levels is never
what you want, and a pinned patch here goes stale on the next release. Pin exactly only if you have
a specific reason to.

`cratestack-macros` and `cratestack-rusqlite` are the crates you import from directly (schema macro and runtime/delegate types, respectively); the `cratestack = { package = "cratestack-sqlite", ... }` line exists purely so the macro-generated `::cratestack::*` paths resolve — it isn't optional, even though you won't `use cratestack::...` anywhere in your own code. `serde` is required for the same reason: the generated code names `serde` directly, so without it the build fails with ``cannot find module or crate `serde` ``.

### Browser-specific build prerequisites

`sqlite-wasm-rs` (used by `rusqlite 0.41` (since 0.19.3; 0.40 before) on wasm32) compiles SQLite's C source to WebAssembly via `cc-rs`. That requires a **wasm-capable clang** on `PATH` — Apple's stock Xcode clang does **not** include the wasm32 backend.

::: code-group

```bash [macOS]
brew install llvm
export CC=/opt/homebrew/opt/llvm/bin/clang   # Apple Silicon
# export CC=/usr/local/opt/llvm/bin/clang    # Intel
```

```bash [Linux]
sudo apt-get install clang lld   # Clang 14+
```

:::

With Emscripten instead, install the [Emscripten SDK](https://emscripten.org/docs/getting_started/downloads.html) and point `CC` at `emcc`.

Then:

```bash
rustup target add wasm32-unknown-unknown
cargo build -p cratestack-rusqlite --target wasm32-unknown-unknown
```

## Schema

Use `provider = "sqlite"` on the `datasource` block. Everything else in your `.cstack` schema works the same:

```cstack
datasource db {
  provider = "sqlite"
  url = env("DATABASE_URL")
}

auth Anonymous {
  id Int
}

model Note {
  id Uuid @id
  title String
  body String
  pinned Boolean
  createdAt DateTime
}
```

::: info
The embedded runtime ignores `auth` blocks and `@@allow` / `@@deny` policies at SQL render time. They still parse and validate; they just don't gate reads or writes. Declare them as if you were on the server — your schema stays portable.
:::

::: info
Nothing on the device fills an `@default(auth().field)` or a database-generated default, so the embedded `Create…Input` keeps those fields: `auth()` ones as required, `dbgenerated()` and registered-function ones as an `Option` *(since 0.17.0, [cratestack#1234](https://github.com/cratestack/cratestack/issues/1234))*. Literal defaults and `now()`/`uuid()`/`cuid()` are filled by the runtime. See [Defaults on the embedded runtime](/reference/field-attributes#defaults-on-the-embedded-runtime).
:::

## Minimal Setup — Native

```rust
use cratestack_macros::include_embedded_schema;
use cratestack_rusqlite::ddl::create_table_sql;
use cratestack_rusqlite::{ModelDelegate, RusqliteRuntime};

include_embedded_schema!("schema.cstack");

fn open_store() -> Result<RusqliteRuntime, Box<dyn std::error::Error>> {
    // On a real device, resolve a writable path your platform considers
    // persistent: `Application.documentsDirectory` on iOS,
    // `Context.getFilesDir()` on Android.
    let runtime = RusqliteRuntime::open("app.db")?;

    // Bootstrap each table the schema defines. Idempotent — runs every
    // app start.
    runtime.with_connection(|conn| {
        conn.execute_batch(&create_table_sql(&cratestack_schema::NOTE_MODEL))?;
        Ok(())
    })?;

    Ok(runtime)
}

fn insert_one(runtime: &RusqliteRuntime) -> Result<(), Box<dyn std::error::Error>> {
    let notes = ModelDelegate::new(runtime, &cratestack_schema::NOTE_MODEL);
    let created = notes
        .create(cratestack_schema::CreateNoteInput {
            id: uuid::Uuid::new_v4(),
            title: "First note".into(),
            body: "Hello.".into(),
            pinned: true,
            createdAt: chrono::Utc::now(),
        })
        .run()?;
    println!("created note {}", created.id);
    Ok(())
}
```

## Minimal Setup — Browser (OPFS)

OPFS `SyncAccessHandle` is **only available inside a Dedicated Worker** per the W3C spec. Install the VFS once inside the worker before opening the database; subsequent `RusqliteRuntime::open(filename)` calls automatically route through it.

```rust
use cratestack_macros::include_embedded_schema;
use cratestack_rusqlite::ddl::create_table_sql;
use cratestack_rusqlite::{opfs, ModelDelegate, RusqliteRuntime};

include_embedded_schema!("schema.cstack");

// Run inside a Dedicated Worker. The async step is one-time (per worker).
async fn open_store() -> Result<RusqliteRuntime, Box<dyn std::error::Error>> {
    opfs::install_opfs_vfs(&opfs::OpfsOptions::default()).await?;
    let runtime = RusqliteRuntime::open("app.db")?;
    runtime.with_connection(|conn| {
        conn.execute_batch(&create_table_sql(&cratestack_schema::NOTE_MODEL))?;
        Ok(())
    })?;
    Ok(runtime)
}
```

`OpfsOptions` lets you tune the SAH pool directory, initial capacity (handles allocated up-front, one per open DB file + journal), and the `clear_on_init` flag (useful for "logged out, clear data" flows).

Main-thread code can still use `RusqliteRuntime::open_in_memory()` for ephemeral state when OPFS isn't available.

::: warning
Calling `opfs::install_opfs_vfs` on the **main thread** returns `OpfsInstallError::NotSupported`. Spawn a Dedicated Worker, run the runtime there, and `postMessage` between main thread and worker.
:::

## Bootstrapping the store without SQL

*(Unreleased on main, [cratestack#1526](https://github.com/cratestack/cratestack/pull/1526), refs [cratestack#1382](https://github.com/cratestack/cratestack/issues/1382).)*

The two setups above run `create_table_sql` for each model by hand, create no indexes, and cannot tell that the schema has changed since the store was made. `include_embedded_schema!` now also emits a `store` module inside `cratestack_schema` that does all three, so the application runs no SQL of its own:

```rust
use cratestack::include_embedded_schema;

include_embedded_schema!("schema.cstack");

use cratestack_schema::store;

fn open_store() -> Result<cratestack::RusqliteRuntime, store::BootstrapError> {
    // Opens (or creates) app.db, creates the tables and indexes, and
    // records which schema built it. Safe to run on every start.
    store::open("app.db")
}
```

The generated module names `::cratestack::RusqliteRuntime`, `::cratestack::rusqlite` and `::cratestack::rusqlite_backend`, so the crate needs the facade as `cratestack` (on the embedded role, `cratestack = { package = "cratestack-sqlite", ... }`, as the [`embedded-cli`](https://github.com/cratestack/cratestack/tree/main/examples/embedded-cli) example declares it).

| In `cratestack_schema::store` | What it does |
| --- | --- |
| `plan()` | The `BootstrapPlan`: the schema's `SCHEMA_SHA256` and the statements, tables first. One `CREATE TABLE IF NOT EXISTS` per model, then one `CREATE [UNIQUE] INDEX IF NOT EXISTS` for each `@unique`, `@@unique` and `@@index`, a `where:` filter included, named as `cratestack migrate` names them. `using:` and `opclass:` are Postgres-only and are dropped. |
| `bootstrap(&mut conn)` | Creates the schema in one transaction, accepts a store that already matches, and returns `BootstrapError::SchemaMismatch` for one that does not. Returns a `BootstrapOutcome`. |
| `bootstrap_or_reset(&mut conn)` | The same, but a different schema wipes the database and creates it again. |
| `open(path)` | `RusqliteRuntime::open(path)`, then `bootstrap`. Returns the runtime. |
| `open_or_reset(path)` | `RusqliteRuntime::open(path)`, then `bootstrap_or_reset`. |

`BootstrapOutcome` is `Created`, `UpToDate` or `Reset`. `BootstrapError` is `Sqlite`, `Runtime` (the open failed before any SQL ran) or `SchemaMismatch`. The runtime half lives in `cratestack_rusqlite::bootstrap`, reachable as `rusqlite_backend::bootstrap`; `store` re-exports `BootstrapPlan`, `BootstrapOutcome` and `BootstrapError`.

### How the schema check works

The bootstrap creates a small `_cratestack_store` table (`key TEXT PRIMARY KEY, value TEXT NOT NULL`) and records two rows in it: `schema_sha256`, the build's `SCHEMA_SHA256`, and `cratestack_version`. On the next start it compares digests:

- **Equal:** the outcome is `UpToDate`. The statements run again, all `IF NOT EXISTS`, so a missing table or index is created and existing rows stay.
- **No digest recorded:** the store was made by hand from the same DDL, or before this existed. The outcome is `Created`: existing tables are left alone with their rows, the missing parts are created and the digest is recorded.
- **Different:** `bootstrap` and `open` fail with `BootstrapError::SchemaMismatch` and **change nothing**. Its `Display` names both digests and the versions. The `_or_reset` forms instead drop **every table and view in the database** (the schema's and any your app added, but not SQLite's own `sqlite_` tables), then create the schema again in the same transaction. The outcome is `Reset`. Use them for a cache that is rebuilt from the server, never for rows that exist only on the device.

The whole bootstrap is one transaction: a statement that fails leaves the database as it was. Only the digest decides a mismatch, not the version, so a CrateStack upgrade that leaves the schema alone does not wipe a store; the version is recorded so a mismatch can say which build wrote the store.

::: warning The digest covers the whole schema
`SCHEMA_SHA256` hashes the schema's meaning, not its text: a comment, a `///` doc, whitespace or re-ordered declarations do not change it. A server-only edit, such as a policy, an index or a view's SQL, does change it, though no embedded table changed. With `open_or_reset` that wipes the store. Read it as "the schema this build was compiled from", not "the tables".
:::

`cratestack_rusqlite::bootstrap::stored_schema(&conn)` reads the recorded digest and version without changing anything: `Ok(None)` for a store that was never bootstrapped, otherwise a `StoredSchema { sha256, version: Option<String> }`. It never creates the table.

There is still no `ALTER TABLE` step. A schema change on a device is a mismatch, and the choices are reset or a migration you write yourself.

## Deleting a store

*(Unreleased on main, [cratestack#1526](https://github.com/cratestack/cratestack/pull/1526), refs [cratestack#1382](https://github.com/cratestack/cratestack/issues/1382).)*

SQLite keeps side files next to a database. Removing only `app.db` leaves its `-wal`, `-shm` and `-journal` files behind.

**Native.** `delete_store(path)` removes the `-wal`, `-shm` and `-journal` files and then the database file itself, and ignores a file that is not there, so deleting a store that was never created, or deleting it twice, succeeds. It returns `std::io::Result<()>`. It is `cratestack::delete_store` on the embedded facade and `cratestack_rusqlite::delete_store`; it is not built for `wasm32`.

```rust
drop(runtime); // close every connection to the store first
cratestack::delete_store("app.db")?;
```

Close every connection first. Unix lets you unlink a file another connection has open, which leaves that connection writing to a file nothing can reach; Windows refuses and `delete_store` returns the error. The sidecars go first, so a failure leaves a main file that still opens, not a database whose log has vanished.

**Browser (OPFS).** `opfs::delete_store(name, &OpfsOptions)` does the same through the SAH pool. Inside a Dedicated Worker:

```rust
use cratestack_rusqlite::opfs;

// Close every RusqliteRuntime on the store first.
opfs::delete_store("app.db", &opfs::OpfsOptions::default()).await?;
```

- It removes `app.db-journal`, `-wal`, `-shm` and then `app.db`, and ignores missing files.
- `options` must name the same `vfs_name` and `directory` the store was opened with. It never wipes the pool (it opens it with `clear_on_init` off) and never changes the default VFS.
- `OpfsDeleteError::InUse(name)`: a connection to the store is still open in this worker, so the pool refused to remove the file. Nothing it cannot remove is removed.
- `OpfsDeleteError::Install(OpfsInstallError)`: the pool could not be opened, `NotSupported` on the main thread. A second tab cannot acquire the pool's exclusive handles either; that comes back as an install error, never as a silent delete.
- `OpfsDeleteError::Vfs(message)`: any other failure.

::: warning Not tested in a browser
The OPFS `delete_store` is compile-checked for `wasm32-unknown-unknown` and has no browser test: cratestack#1526 records "OPFS in a browser: not done". `InUse` is recognised from the pool's error text (`FileInUse`), and what a second tab does is the PR author's reading of the pool, neither run. Try it in a browser before relying on it.
:::

## Filtering, Ordering, Paging

The fluent delegate API mirrors the server side. Field accessors are emitted by `include_embedded_schema!` per model:

```rust
let pinned_first = notes
    .find_many()
    .where_(cratestack_schema::note::pinned().is_true())
    .order_by(cratestack_schema::note::createdAt().desc())
    .limit(20)
    .run()?;
```

`where_expr`, `and`, `or`, and relation filters from `cratestack-sql` all work here.

Relation filters and sorts here read the raw related table. On the server role they apply the
related model's read policy and `@@soft_delete` filter *(since 0.13.0)*; the embedded role enforces
no policy by design, so it ignores that scope, sees tombstoned related rows, and evaluates a
filter or sort over a self-relation (a model related to its own table) uncorrelated, as before.
A hand-built relation filter or sort still has to pass a `RelatedReadScope`, which every
relation-hop constructor takes since 0.13.0: `<RELATED>_MODEL.related_read_scope()` or
`RelatedReadScope::Unscoped`. The embedded backend ignores it either way. See
[Relation filters and sorts](/reference/auth-support-matrix#relation-filters-and-sorts).

## Storage Class Choices

Embedded apps live or die by data fidelity, so the binding layer commits to canonical representations rather than relying on SQLite's loose typing:

| `SqlValue` variant | Stored as | Notes |
| --- | --- | --- |
| `String`, `Cuid` | TEXT | as-is |
| `Int` | INTEGER | |
| `Float` | REAL | |
| `Bool` | INTEGER (0/1) | decoder coerces back to `bool` |
| `Bytes` | BLOB | |
| `Uuid` | TEXT | canonical hyphenated lowercase form |
| `DateTime<Utc>` | TEXT | RFC 3339 UTC, microsecond precision |
| `Json` | TEXT | compact serde JSON |
| `Decimal` | TEXT | canonical string — **exact precision**, no float coercion |

The DDL generator declares every column with `BLOB` affinity to preserve those storage classes. TEXT or NUMERIC affinities would silently convert numeric-looking text and lose Decimal precision; BLOB is the only affinity that respects what you bind.

::: warning
Because columns use BLOB affinity, integer primary keys do **not** alias the SQLite rowid. Production schemas typically use UUID PKs anyway. If you specifically need auto-increment, apply your own `CREATE TABLE` statement via `RusqliteRuntime::with_connection` instead of the generic DDL helper.
:::

## Soft Delete and Audit

`@@soft_delete` works embedded: `DELETE` calls become `UPDATE` of the soft-delete column, and every `find_*` automatically filters rows where the soft-delete column is non-null. Relation filters and sorts do not: they still see tombstoned related rows. `@@audit` and `@@emit` are currently **no-ops** in `include_embedded_schema!` — the local-journal / local-event-bus implementations land in a follow-up release (they need a sync-engine design pass first).

## The FFI Boundary

The embedded runtime is sync, so it slots into FFI bridges (e.g. `flutter_rust_bridge` on native, `wasm-bindgen` in the browser) without an async runtime to drag along. The boundary helpers in `cratestack_rusqlite::ffi` give you a small envelope to encode requests and responses across the language gap:

```rust
use cratestack_rusqlite::ffi::{
    OperationRequest, OperationResponse, json_request_from, json_response_into,
};

// In your cdylib entry point (FFI) or wasm-bindgen module (browser):
fn ffi_call(runtime: &cratestack_rusqlite::RusqliteRuntime, bytes: &[u8]) -> Vec<u8> {
    let request = match json_request_from(bytes) {
        Ok(req) => req,
        Err(err) => return json_response_into(
            &OperationResponse::err("bad_request", err.to_string()),
        ),
    };
    json_response_into(&dispatch(runtime, request))
}
```

The `dispatch(...)` function lives in your app crate — it knows the specific model types and routes each `(model, kind)` pair to the right delegate call. See `cargo run --example sqlite_ffi_dispatch -p cratestack-sqlite` in the framework repository for a complete template.

## Examples in the Framework Repo

Cargo-native examples (run with `cargo run --example <name> -p cratestack-sqlite`):

1. **`sqlite_quickstart`** — smallest working program: open in-memory DB, bootstrap one table, CRUD a row.
2. **`sqlite_offline_first`** — file-backed DB, two models, `Decimal` money preserved exactly, filtering and partial updates.
3. **`sqlite_ffi_dispatch`** — the JSON-bytes FFI dispatcher you'd wrap with `flutter_rust_bridge`.

Standalone workspace examples under [`examples/`](https://github.com/cratestack/cratestack/tree/main/examples) — pick the one that matches your deployment shape:

| Example | Host | Notes |
| --- | --- | --- |
| [`embedded-cli`](https://github.com/cratestack/cratestack/tree/main/examples/embedded-cli) | `clap`-driven CLI | Smallest end-to-end shape; no async. |
| [`embedded-browser-vite`](https://github.com/cratestack/cratestack/tree/main/examples/embedded-browser-vite) | Vite + wasm in a Dedicated Worker | OPFS persistence. Sibling: `embedded-browser-webpack`, `embedded-browser-vite-pwa`. |
| [`react-vite-daisyui`](https://github.com/cratestack/cratestack/tree/main/examples/react-vite-daisyui) | React + Tailwind 4 + DaisyUI 5 | Same wasm/OPFS shape with a real component library on top. |
| [`react-nextjs-daisyui`](https://github.com/cratestack/cratestack/tree/main/examples/react-nextjs-daisyui) | Next.js App Router | All three CrateStack surfaces in one app: wasm in the browser, napi-rs on the Node side, typed HTTP client. PWA + offline-first sync. |
| [`tauri-web`](https://github.com/cratestack/cratestack/tree/main/examples/tauri-web) / [`tauri-native`](https://github.com/cratestack/cratestack/tree/main/examples/tauri-native) | Tauri 2 desktop | Wasm-in-webview vs. native-Rust shell variants. |
| [`embedded-flutter`](https://github.com/cratestack/cratestack/tree/main/examples/embedded-flutter) | Flutter + `flutter_rust_bridge` | macOS / Android / iOS. |
| [`embedded-expo`](https://github.com/cratestack/cratestack/tree/main/examples/embedded-expo) | React Native + Expo native module | JSON FFI envelope across the JS↔native boundary. |
| [`embedded-daemon`](https://github.com/cratestack/cratestack/tree/main/examples/embedded-daemon) | tokio + `notify` daemon | Demonstrates the **async-around-sync** pattern — see the [companion guide](/guides/async-io-with-embedded-sqlite). |
| [`embedded-webhook`](https://github.com/cratestack/cratestack/tree/main/examples/embedded-webhook) | axum HTTP server with its own SQLite | Same `spawn_blocking` pattern; the "small service with state" shape. |

If you're embedding the SQLite path inside a tokio process (server, daemon, anything async), read **[Async I/O with Embedded SQLite](/guides/async-io-with-embedded-sqlite)** next — it covers the `spawn_blocking` seam that the daemon and webhook examples exist to demonstrate.

## Limits Today

The embedded backend is intentionally focused. The following are **not** implemented as of 0.7.15:

- policy enforcement at the storage layer (by design — see above)
- `@@audit` and `@@emit` — directive parses, codegen is no-op, follow-up release will add the local journal + event bus
- idempotency middleware (HTTP-layer concept; embedded apps already control retries)
- generated HTTP routes (no transport in the embedded macro)
- richer migration tooling (apps typically use `CREATE TABLE IF NOT EXISTS` + ad-hoc `ALTER TABLE` migrations)

## Read Next

1. [Field Attributes](/reference/field-attributes) for the schema surface available on every target
2. [Scalars](/reference/scalars) including the `Decimal` precision contract that round-trips through SQLite TEXT storage
3. [Quickstart](/getting-started/quickstart) for the server-side path
