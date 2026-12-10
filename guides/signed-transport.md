---
title: Signed transport (COSE envelope layer)
description: Open signed requests and seal every response of a generated REST or RPC router with the `EnvelopeLayer`, per op, in front of rate limiting and idempotency.
---

# Signed transport (COSE envelope layer)

::: warning
**Since CrateStack 0.14.0** ([cratestack#1006](https://github.com/cratestack/cratestack/issues/1006));
it was first published as 0.13.1, which is yanked because it made breaking changes in a patch release.
The design is
[ADR 0006](/internals/cose-envelope-adr). The generated Rust client signs from the first
release after 0.14.2 ([cratestack#1007](https://github.com/cratestack/cratestack/issues/1007),
see [The Rust client](#the-rust-client)); TypeScript clients sign since 0.19.4 (see
[The TypeScript client](#the-typescript-client)); binding v1, including the AAD, froze in 0.15.0
(cratestack#1082). **Binding version 2 (0.15.2, [cratestack#1123](https://github.com/cratestack/cratestack/issues/1123))
is a breaking wire change:** the AAD binds the digest of the op being called instead of the whole
schema's, so a server-only schema edit no longer refuses every signed client, and a version 2
server refuses version 1 messages. Upgrade servers and clients together, and see
[Evolving a schema under signed clients](#evolving-a-schema-under-signed-clients).
:::

`EnvelopeLayer` is a tower layer for the generated REST and RPC routers. It opens
signed requests (COSE_Sign1 or COSE_Mac0 bodies), hands the router the plain CBOR payload
they wrap, and seals the router's response against the same request. A signature then
covers the payload **and** what the request was for: the service, the method, the route and
its parameters, the query, the op's wire contract, and the `Idempotency-Key` / `If-Match` headers.

This is ADR 0006's P0 scope: unary messages and `nonce` replay protection. Streams (`chain`
mode) are P1, so through 0.24.0 a signed request never got a *sealed* stream (see [Limits](#limits)); the one
exception is a subscription marked `@frames(unsigned)`, whose open is signed and whose frames are
plain hints (see [Signed subscriptions](#signed-subscriptions-frames-unsigned)). *(Unreleased on main
(after 0.24.0).)* The server half of `chain` mode, [Signed streams](#signed-streams-chain-mode), and the
`window` replay mode for device keys, [Device counters](#device-counters-window-replay-mode), are on
`main`; so are the Rust client's chain verification, [Reading a signed stream](#reading-a-signed-stream-from-the-rust-client),
the TypeScript client's, [Signed streams from TypeScript](#signed-streams-from-typescript), and
[signed subscriptions in chain mode](#signed-subscriptions-in-chain-mode) (Dart verifies nothing).

Use it when a TLS terminator, a proxy or a message queue sits between the client and the
service and must not be able to alter or replay a request: payments, device commands,
service-to-service calls across a trust boundary. The layer is opt-in per op. The digest a
signed request binds is its **op's contract digest**: it moves only when that op's wire shape
does, so a policy, an index, SQL, a validator, another op or a new procedure leaves every older
client working (cratestack#1123, see
[Evolving a schema under signed clients](#evolving-a-schema-under-signed-clients)).

## Enable it

The server facades carry two features, both off by default:

| Feature | What it adds |
| --- | --- |
| `envelope` | `cratestack::envelope_layer` (the layer and its traits) and a generated `cratestack_schema::axum::envelope_layer(..)` per schema. No crypto crate: bring your own `ServerEnvelope`. |
| `cose` | `envelope`, plus the COSE envelope: `cratestack::cose` is a re-export of `cratestack-cose`, and `CoseEnvelope` is the default `ServerEnvelope`. |

```toml
cratestack = { package = "cratestack-pg", version = "0.14", features = ["cose"] }
# or `package = "cratestack-api"` for a `db = None` service
```

Without `cose` (with or without `envelope`), no `cratestack-cose`, `p256` or `ed25519-dalek`
is in the facade's graph. The generated `envelope_layer` follows the feature of the facade a
schema is compiled through, so one crate turning `envelope` on changes nothing for another
crate's schemas in the same build.

## Wire it

Build the COSE envelope, then the layer through the schema's generated
`envelope_layer(envelope, policy, audience)`. It picks the schema's transport (REST or RPC),
its route descriptors and its `ACCEPTED_CONTRACTS`, and returns the builder:

```rust
use std::sync::Arc;

use cratestack::cose::{CoseEnvelope, CoseMode, Ed25519Signer, StaticVerifierResolver};
use cratestack::envelope_layer::EnvelopeMode;
use cratestack::InMemoryNonceStore;

// The server's signing key, and the client keys it accepts.
let resolver = StaticVerifierResolver::new().with_key(client_verify_key);
let envelope = CoseEnvelope::server(
    CoseMode::Sign1,
    Arc::new(server_signer),          // an `Ed25519Signer`, or any `CoseSigner`
    Arc::new(resolver),               // any `CoseVerifierResolver`
    Arc::new(InMemoryNonceStore::new()),
)
.build()?;

let envelope_layer =
    cratestack_schema::axum::envelope_layer(envelope, EnvelopeMode::Required, "payments")
        .mount_prefix("/api") // the router is nested under /api
        .build()?;

let router = generated_router
    .layer(idempotency_layer)
    .layer(rate_limit_layer)
    .layer(envelope_layer); // last, so it runs first
let app = axum::Router::new().nest("/api", router);
```

- **`audience`** is this service's configured logical id, which every binding carries. It is
  not the `Host` header, must not be empty, and must differ from the audience this service
  seals its own outbound requests for.
- **The nonce store** is the replay cache. `InMemoryNonceStore` protects one process; behind
  several replicas use a shared one, such as `cratestack_cose::auth::AuthNonceStore::redis(url)`
  (the `auth` feature of a direct `cratestack-cose` dependency; see the crate README for the
  Redis requirements).
- **`.build()`** refuses an empty audience, a missing policy or transport, an empty REST
  route table, a zero body limit, an `allow_unresolved` template not starting with `/`, and
  an envelope whose media type is not `application/cose` or a type it claims.

The builder's calls commute: `.mount_prefix(..)` wins over the prefix the generated function
passes (the root), whichever order they come in. The other builder calls:

| Call | Default | Purpose |
| --- | --- | --- |
| `.mount_prefix("/api")` | `""` | Where the router is `nest`ed. Required for a nested router: without it nothing resolves, and every request fails closed (or, under a non-`Required` `unresolved_mode`, passes unsigned; see [Fail closed](#fail-closed)). |
| `.allow_unresolved(["/health"])` | none | Hand-written routes merged into the generated router before the layer. |
| `.unresolved_mode(mode)` | the policy's | Explicit opt-out of fail-closed for unbindable routes. |
| `.principal_mapper(..)` | `ThumbprintPrincipal` | What the signer is charged to. |
| `.response_seal_policy(..)` | `AcceptNamesEnvelope` | Under `Optional`, which unsigned responses are sealed. |
| `.max_body_bytes(n)` | `DEFAULT_MAX_BODY_BYTES` | The request body the layer buffers (`413` beyond). |
| `.stream_checkpoint(StreamCadence { .. })` *(unreleased on main (after 0.24.0))* | 64 items, 32 KiB, 2 s | When a signed `@stream` answer in [chain mode](#signed-streams-chain-mode) emits a checkpoint. A zero limit is refused by `.build()`. |
| `.max_contract_trials(n)` | `DEFAULT_MAX_CONTRACT_TRIALS` (4) | For a request that names no digest (no `Cratestack-Contract` header), how many of the op's accepted digests are tried, newest first. |

Without the generated function, `EnvelopeLayer::builder(envelope, audience,
cratestack_schema::ACCEPTED_CONTRACTS)` takes `.policy(..)` and one of `.rest(prefix,
cratestack_schema::axum::ROUTE_TRANSPORTS)`, `.rpc(prefix)` or `.binding_resolver(..)`;
neither the policy nor the transport has a default.

### Placement

The layer must be the **last** `.layer(..)` on the generated router, applied **before** the
router is `nest`ed or `merge`d:

- **Last, so it runs first.** The rate limiter and the idempotency layer key on the
  `VerifiedPrincipal` it inserts (`cose:<hex thumbprint>` by default), so a signed client needs
  neither `Authorization` nor `ConnectInfo`. The idempotency layer hashes the opened payload,
  so a client that re-seals a retry (a new `cti` under the same `Idempotency-Key`) gets the
  stored response, sealed afresh for the new request.
- **Through `Router::layer`**, so `MatchedPath` and the path parameters are in the request.
  A `ServiceBuilder` around the whole app loses them, and `nest_service` never sets
  `MatchedPath` for the outer mount.
- **An IP-level limiter outside it.** Verification, with its key-resolver and nonce-store
  lookups, runs **before** rate limiting, and under `Optional` so does signing every response
  to a signed or nonce-bound request. Bound what an unauthenticated flood can cost with a
  limiter in front of the envelope.

The generated routers' default body limit applies to the payload after opening. The layer's
own cap, `DEFAULT_MAX_BODY_BYTES`, is that limit plus 16 KiB of envelope overhead; raise it
with `.max_body_bytes(..)` if the router gets a larger limit.

### Keys that change at run time

*(Since 0.15.4, [cratestack#1149](https://github.com/cratestack/cratestack/issues/1149); through 0.15.3 write your own `CoseVerifierResolver`.)*
`StaticVerifierResolver` is fixed when you build it. For devices or peers that enrol after the
server starts, use `cratestack_cose::RegistryVerifierResolver`: share it as an `Arc`, give the
envelope one clone as its `CoseVerifierResolver`, and keep one for `register` and `revoke`.

```rust
use std::sync::Arc;
use cratestack::cose::{CoseEnvelope, CoseMode, CoseVerifierResolver, RegistryVerifierResolver};

// Bound the registry if callers can trigger registrations.
let registry = Arc::new(RegistryVerifierResolver::with_max_keys(10_000));

let envelope = CoseEnvelope::server(
    CoseMode::Sign1,
    Arc::new(server_signer),
    registry.clone() as Arc<dyn CoseVerifierResolver>,
    Arc::new(InMemoryNonceStore::new()),
)
.build()?;

// At enrolment: returns the kid (first 8 bytes of the key's RFC 9679 thumbprint).
let kid = registry.register(device_verify_key.clone())?;

// On sign-out: remove exactly this key...
registry.revoke_key(&device_verify_key);
// ...or everything filed under the kid (see the collision note below).
registry.revoke(&kid);
```

- **Key types.** Ed25519, ESP256, and both HMAC algorithms (256/64 and 256/256).
- **`with_max_keys(n)`** is a hard bound. A new key past it fails with `Conflict`; registering a key
  that is already present succeeds even when the registry is full. `new()` is unbounded.
- **Concurrency.** Each call takes one short `std` `RwLock`, never held across an `.await`. A
  `register` or `revoke` is atomic with respect to `resolve`, and a `register` that returned is
  visible to every later `resolve`. A request whose `resolve` already returned the key still
  finishes verifying with it, so a revocation applies to requests that resolve after it returns,
  not to ones already in flight.
- **Per process.** The state lives in memory. Every replica needs the same registrations (and a
  shared nonce store, see above), and a restart starts empty: re-register from your own store.
- **Collisions.** The `kid` is only 8 bytes. `revoke(kid)` removes every key under it: both
  algorithms of one HMAC secret, and any unrelated key whose `kid` happens to collide. To cut off
  one device, use `revoke_key(&key)`.
- **Unknown and revoked look the same.** An unknown `kid` resolves to no keys (not an error), so a
  revoked key and a never-registered one both get the coarse, unsigned `401`.
- `len()` and `is_empty()` report how many keys are held.

## Publishing the server's keys and pinning them

::: warning
**Unreleased on main (after 0.24.0)**, [cratestack#1541](https://github.com/cratestack/cratestack/pull/1541),
the first slice of [#1012](https://github.com/cratestack/cratestack/issues/1012) (ADR 0006 section 8).
**The generated clients do not store the pins yet** (#1012 is open: the Rust
client has no enrolment flow to hook into). The Rust client and TypeScript can fetch the key set and pin it
(`fetch_pinned_server_keys`, `fetchPinnedServerKeys`); Dart has no fetch-and-pin yet. You join the pieces in
your own code.
:::

A client that verifies the server's sealed responses needs the server's verification keys. Hand
them out over a plain endpoint and trust only the ones pinned at enrolment: the key set is fetched
over the network, so a key in it is never trusted on its own.

**Publish.** `cratestack_axum::cose_keys::cose_keys_router(&[CoseVerifyKey])` (feature `cose`)
serves a COSE_KeySet at `/.well-known/cratestack/cose-keys` (`Content-Type:
application/cose-key-set`, `Cache-Control: public, max-age=300`). Merge it next to `jwks_router`.

```rust
// The signing key first, then the keys kept for rotation.
let keys = [new_signer.verify_key(), old_signer.verify_key()];
let app = axum::Router::new()
    .merge(generated_router.layer(envelope_layer))
    .merge(cratestack_axum::cose_keys::cose_keys_router(&keys)?); // no state, no layer
```

- It takes `CoseVerifyKey`s only, which hold no private half, and refuses an HMAC key (a MAC
  secret is the signing key) with a `Validation` error, as it does an empty or oversized set
  (at most 32 keys, `MAX_KEYSET_KEYS`). No private key can reach the endpoint.
- The set is encoded once, when the router is built. Ed25519 and P-256 keys are supported; each
  COSE_Key carries `kty`, `kid` (the first 8 bytes of the RFC 9679 thumbprint), `alg` and the
  public coordinates, in deterministic order.
- The route is a plain `GET`; mount it outside the envelope layer, or under a policy that leaves
  it `Off`, since a client fetches it before it can verify anything.
- Constants: `COSE_KEYS_WELL_KNOWN_PATH`, `COSE_KEY_SET_MEDIA_TYPE` (in
  `cratestack_cose::keyset`) and `COSE_KEYS_CACHE_CONTROL`.

**Pin at enrolment.** `cratestack_auth::EnrollResponse` gains `server_key_thumbprints` (wire name
`serverKeys`; skipped when empty, so existing golden bytes are unchanged). Fill it with
`cratestack_cose::keyset::pin_of(&key)` for every key the server will sign with, old and new
together: each is the full 32-byte thumbprint as 43 characters of unpadded base64url. **Breaking
for code that builds `EnrollResponse` with a struct literal:** add
`server_key_thumbprints: Vec::new()`. No built-in enrolment handler fills the field for you.

**Verify.** On the client, `parse_pins(&response.server_key_thumbprints)?` gives the pins, and
`PinnedVerifierResolver::from_keyset(&bytes, &pins)?` (or `::new(decode_cose_keyset(&bytes)?,
&pins)`) is a `CoseVerifierResolver` that resolves only published keys whose thumbprint was
pinned. A published but unpinned key is unknown, however well it verifies. If none of the
published keys is pinned it fails with a `Validation` error, because the client was handed the
wrong set. `decode_cose_keyset` is as strict as the encoder is deterministic: an unknown or
private (`d`) parameter, a `kid` that is not the key's own thumbprint prefix, an `alg` that does
not match the key type, an off-curve point and trailing bytes are all refused.

**Rotation.** Publish the new key first and keep the old one after it, and put *both* thumbprints
in the enrolment response; the `kid` on each sealed response then selects the key. A key added
later is not trusted by a client that pinned earlier: the pin, not the set, is the trust anchor,
so the set may be cached for five minutes at worst delaying a new key, never granting trust.
Devices enrolled before a rotation need re-pinning to learn a key you add afterwards.

Tests: `crates/cratestack-cose/tests/keyset.rs`, `crates/cratestack-axum/src/cose_keys_tests.rs`.

### Fetching and pinning from the Rust client

*(Unreleased on main (after 0.24.0), [cratestack#1557](https://github.com/cratestack/cratestack/pull/1557), refs [#1012](https://github.com/cratestack/cratestack/issues/1012).)*
Rust client, feature `cose`. **Nothing calls these for you:** the Rust client has no enrolment flow, so the caller
passes the pins from `EnrollResponse.server_key_thumbprints`. TypeScript has its own
[`fetchPinnedServerKeys`](#fetching-and-pinning-from-the-typescript-client); Dart does not fetch or pin yet, and no
generated client stores pins.

```rust
use cratestack_client_rust::{fetch_pinned_server_keys, pin_server_keys};

// Fetch over an HttpTransport and pin in one step.
let resolver = fetch_pinned_server_keys(&transport, &base_url, &enroll.server_key_thumbprints).await?;
// Or pin bytes you fetched yourself.
let resolver = pin_server_keys(&keyset_bytes, &enroll.server_key_thumbprints)?;
// Then hand it to CoseEnvelope::client(..) as the response verifier.
```

Both return a `PinnedVerifierResolver` limited to the keys whose thumbprint is among the pins.

**The trust rule: a key is trusted because its thumbprint was pinned, never because the server served it.** The
key set is only a carrier for key bytes. A response signed by a published key that is not pinned fails as
`EnvelopeError::Unverified`, however well it verifies.

**Limits of the fetch** (`fetch_pinned_server_keys`):

- It `GET`s `/.well-known/cratestack/cose-keys` under `base_url` (the origin plus any mount prefix; a missing
  trailing slash is added) with `Accept: application/cose-key-set`, and follows **no redirect** (the transport
  contract).
- The answer must be a `2xx` with `Content-Type: application/cose-key-set` (parameters after `;` are ignored) and
  at most `MAX_KEY_SET_BYTES` (16 KiB). The body is counted as it arrives, so an oversized one stops the read. Any
  other status, media type or length is `ClientError::InvalidResponse`, and nothing is pinned.
- No pins is `ClientError::BadInput` ("the enrolment response pinned no server keys"): with nothing pinned there
  is nothing to trust. A malformed pin is refused **before** any network use. A key set that is not a valid
  COSE_KeySet, or has no pinned key, is `ClientError::Codec`.
- `PinnedVerifierResolver` needs **at least one** pin to match a published key, not all of them (existing
  behaviour).

**Key id vectors.** `crates/cratestack-cose/tests/vectors/keys.json` is the shared file (`be5de2f4bcdc383a` for the
Ed25519 test key). The Rust test recomputes every entry from its key material, and the TypeScript conformance suite
and the Dart vector body assert that a thumbprint equals the vector's and the `kid` is its first 8 bytes. TypeScript
and Dart bind the Rust `cratestack-cose`, so they have no thumbprint code of their own.

### Pinning from the TypeScript client

*(Unreleased on main (after 0.24.0), [cratestack#1559](https://github.com/cratestack/cratestack/pull/1559), refs [#1010](https://github.com/cratestack/cratestack/issues/1010).)*
`pinnedServerKeys(keyset, pins)` from `@cratestack/cbor/cose` (and the `/cose` subpaths of
`@cratestack/cbor-web` and `@cratestack/cbor-node`) is the TypeScript counterpart of `pin_server_keys`. It is
`async`, and it is `PinnedVerifierResolver` through WASM or the napi addon: there is no thumbprint code in
TypeScript. It narrows a COSE_KeySet you fetched yourself to the keys whose RFC 9679 thumbprint was pinned at
enrolment, in the shape `createCoseClient` takes as `serverKeys`.

```ts
import { createCoseClient, pinnedServerKeys } from "@cratestack/cbor/cose";

const response = await fetch(`${origin}/.well-known/cratestack/cose-keys`);
const keyset = new Uint8Array(await response.arrayBuffer());
const cose = await createCoseClient({
  signer: { type: "ed25519-seed", seed },
  // `pins` are the enrolment response's `serverKeys`: unpadded base64url thumbprints.
  serverKeys: await pinnedServerKeys(keyset, pins),
  audience: "payments",
});
```

- **The trust rule is the Rust client's.** A key in the set that was not pinned is not returned, however well it
  verifies. A malformed set or pin, and a set in which none of the keys is pinned, throw `CoseFailure` with code
  `misuse`.
- **`pinnedServerKeys` takes the bytes.** Unlike `fetch_pinned_server_keys`, the request, the media type and size
  checks, and refusing a redirect are yours with this one. Prefer
  [`fetchPinnedServerKeys`](#fetching-and-pinning-from-the-typescript-client), which does them.
- **Nothing stores the pins.** No generated TypeScript client reads the enrolment response or keeps the pins
  ([#1012](https://github.com/cratestack/cratestack/issues/1012) stays open for it and for Dart).

### Fetching and pinning from the TypeScript client

*(Unreleased on main (after 0.24.0), [cratestack#1568](https://github.com/cratestack/cratestack/pull/1568), refs [#1012](https://github.com/cratestack/cratestack/issues/1012).)*
`fetchPinnedServerKeys(baseUrl, pins, { fetch?, init? })` from `@cratestack/cbor/cose` (Node and browser) is the
TypeScript twin of `fetch_pinned_server_keys`, with the same rules and refusals. `pins` is the enrolment response's
`serverKeys`; the result is the `serverKeys` for `createCoseClient`. `pinServerKeys(keyset, pins)` does the pinning
alone for bytes you already hold (it adds the checks below to `pinnedServerKeys`).

```ts
import { createCoseClient, fetchPinnedServerKeys, ServerKeysError } from "@cratestack/cbor/cose";

try {
  // `origin` plus any mount prefix: GETs `${origin}/.well-known/cratestack/cose-keys`.
  const serverKeys = await fetchPinnedServerKeys(origin, enrolment.serverKeys);
  const cose = await createCoseClient({ signer, serverKeys, audience: "payments" });
} catch (error) {
  if (error instanceof ServerKeysError) console.error(error.code); // "bad-input" | "invalid-response" | "codec"
  throw error;
}
```

- **The request.** A plain `GET` asking for `application/cose-key-set`, with `redirect: "manual"`: no redirect is
  followed. `options.fetch` replaces the global `fetch`; `options.init` adds a `signal` or a dispatcher, but `method`,
  `headers`, `redirect` and `body` cannot be overridden. A base URL without a trailing slash keeps its mount prefix.
- **`invalid-response`** (nothing is pinned): any non-2xx answer, any `Content-Type` other than
  `application/cose-key-set` (parameters ignored), and a body over `MAX_KEY_SET_BYTES` (16 KiB), which is enforced
  while the body is read, so an endless body is cut off.
- **`bad-input`:** `pins` is empty, so the server pinned nothing. **`codec`:** a malformed pin (not 43 characters of
  canonical unpadded base64url), a tampered or malformed key set, or a set with none of the pinned keys. A bad pin is
  refused before any request. Note that `pinServerKeys` throws `ServerKeysError` `codec` where `pinnedServerKeys`
  throws `CoseFailure` `misuse`.
- **Only pinned keys come back.** A published key whose thumbprint was not pinned is not trusted, however well it
  verifies; during a rotation pin both keys. The decoder and the thumbprint match are `cratestack-cose`'s, through
  `pinnedServerKeys`.
- **Also exported:** `COSE_KEYS_WELL_KNOWN_PATH` (`/.well-known/cratestack/cose-keys`), `COSE_KEY_SET_MEDIA_TYPE`
  (`application/cose-key-set`) and `MAX_KEY_SET_BYTES`.
- **Not done:** Dart has no fetch-and-pin (it has no COSE key set decoder yet), and nothing stores the pins.

Tests: `packages/cratestack-cbor/tests/server-keys.test.ts` (URL, accept header, no redirect, rotation, an unpinned,
tampered, truncated or garbage set, no or bad pins, a 404, a 500, a redirect, a wrong content type, an oversized and
an endless body).

## Sign1 devices and Mac0 services on one router

::: warning
**Unreleased on main (after 0.24.0)**, [cratestack#1542](https://github.com/cratestack/cratestack/pull/1542)
(refs [#1078](https://github.com/cratestack/cratestack/issues/1078)). Additive.
:::

A `CoseEnvelope` has one mode, so one router could not accept both device requests (COSE_Sign1)
and service requests (COSE_Mac0). `envelope_layer::CompositeEnvelope::new(sign1, mac0)` (feature
`cose`) is a `ServerEnvelope` over two server-role envelopes, and goes anywhere an envelope does:
the generated `envelope_layer(..)` takes it, as does `EnvelopeLayer::builder(..)`, on REST and
RPC under any policy.

```rust
use cratestack::envelope_layer::CompositeEnvelope;

// Two ordinary server envelopes, each with its own signer, resolver and nonce store.
let sign1 = CoseEnvelope::server(CoseMode::Sign1, Arc::new(server_signer), Arc::new(devices),
    Arc::new(InMemoryNonceStore::new())).build()?;
let mac0 = CoseEnvelope::server(CoseMode::Mac0, Arc::new(server_mac_signer), Arc::new(services),
    Arc::new(InMemoryNonceStore::new())).build()?;

let composite = CompositeEnvelope::new(sign1, mac0)?; // optionally .unsigned_reply(CoseMode::Sign1)
let envelope_layer = cratestack_schema::axum::envelope_layer(composite, policy, "payments").build()?;
```

- **The leading CBOR tag alone picks the envelope.** `0xd2` (tag 18) goes to the Sign1 envelope and
  `0xd1` (tag 17) to the Mac0 one. Any other leading byte (no tag, a non-minimal tag, an empty
  body) is the layer's coarse unsigned `401`, with no key lookup. The `cose-type` parameter of
  `Content-Type`, `Accept` and the key id never select an envelope.
- **No fallback, no crossing.** A refusal by the chosen envelope is final; the other is never
  tried, so a Mac0 message never reaches the device keys nor a Sign1 message the service keys.
  Each inner envelope also refuses the other tag and algorithm family on its own, and the
  composite checks the verified algorithm against the form.
- **The response is in the request's form.** A Mac0 request is answered with `cose-mac0`, a Sign1
  request with `cose-sign1`, so a caller is never asked to verify with a key it does not hold. The
  principal is the usual `cose:<hex thumbprint>` of whichever key verified.
- **`new` refuses** (`Validation`) a swapped pair, a client-role envelope, or two envelopes of one
  mode, so a wiring mistake fails at startup, not on the first request.

**Limit: an unsigned request has no form to answer in.** Under `Optional` with a
`Cratestack-Nonce`, an unsigned request can have its response sealed; under the composite there is
no request form to follow, so that response is a local `500` **unless you call
`.unsigned_reply(CoseMode)`**, which names the mode to seal it in. The composite never picks one
for you. Also not covered: streams (ADR 0006 P1; see [Limits](#limits)).

Tests: `crates/cratestack-axum/src/envelope_layer/tests/composite*.rs`.

## Device counters: `window` replay mode

::: warning
**Unreleased on main (after 0.24.0)**, [cratestack#1546](https://github.com/cratestack/cratestack/pull/1546)
(refs [#1014](https://github.com/cratestack/cratestack/issues/1014), ADR 0006 section 5). Additive, server
side only. **The client-side counter is not part of this change** (the [offline
queue](#the-offline-queue) is the one place that has it, Rust and SQLite only), the idempotency key
derived from `(kid, cti)` is not built, and the generated layer has no switch that picks `window` per
key class.
:::

`nonce` mode (`CoseEnvelope::server`) refuses a request whose `iat` is outside a skew window and
remembers every `cti` it has seen. That does not suit a device that queued a mutation offline and
uploads it days later: the request is too old. `window` mode (`CoseEnvelope::server_windowed`)
drops the clock check and tracks, per `kid`, the highest counter accepted plus a bitmap of the
counters seen just below it (RFC 4303 section 3.4.3). State is O(1) per device, a request stays valid however
long it waited while its counter is new, and out-of-order delivery inside the window is tolerated.

```rust
use std::sync::Arc;

use cratestack::cose::{CoseEnvelope, CoseMode};
use cratestack::InMemoryReplayWindowStore;

let envelope = CoseEnvelope::server_windowed(
    CoseMode::Sign1,
    Arc::new(server_signer),
    Arc::new(device_resolver),                      // any `CoseVerifierResolver`
    Arc::new(InMemoryReplayWindowStore::default()), // 64 counters
)
.build()?;
```

- **The counter is the request's `cti`**: a minimal big-endian integer of 1 to 4 bytes (a `u32`).
  A random 16-byte `cti`, or a non-minimal counter such as `00 01`, is the coarse `401`. A client
  seals under a counter with `SealCall::counter(n)` or `CoseEnvelope::with_counter(n)`;
  `CoseEnvelope::counter_cti(n)` is the byte form.
- **`iat` is not compared with the clock.** A request signed days ago opens while its counter is
  new. That is the point, and the cost: a sealed request that was captured and never delivered stays
  replayable until newer counters push it below the window, so keep it for device keys.
- **The window** is the 64 counters `highest - 63 ..= highest` by default, up to 256
  (`DEFAULT_WINDOW`, `MAX_WINDOW`). A counter above the highest moves the window; one inside it
  and unseen is accepted (out of order is fine); one seen already is a replay; one at or below the
  floor (`highest - window`) is too old. All three refusals are the same coarse `401`, so a client
  cannot tell them apart.
- **The counter is recorded only after the signature verified**, so a forged message cannot burn
  a legitimate counter.
- **It fails closed.** A store that cannot answer (Redis or Postgres down) makes the request a
  `500` and the handler never runs. Nothing is accepted on an error.
- **`nonce` mode is unchanged** and stays the mode for service keys. The composite
  ([above](#sign1-devices-and-mac0-services-on-one-router)) takes one Sign1 and one Mac0 envelope,
  so a `server_windowed` Sign1 envelope for devices next to a `server` Mac0 envelope for services
  fits it; two Sign1 envelopes (one `window`, one `nonce`) do not, and nothing else picks the mode
  per key class yet.

Pick the store by how many replicas answer:

| Store | Where | Notes |
| --- | --- | --- |
| `InMemoryReplayWindowStore::new(window)` / `::default()` | `cratestack-core` (re-exported by the facades) | One process. State is lost on restart, which reopens the window for every device. |
| `SqlxReplayWindowStore::new(pool)` | `cratestack-sqlx`, re-exported by `cratestack-pg` (feature `postgres`) | One conditional `INSERT .. ON CONFLICT DO UPDATE .. WHERE` per counter over a `bit(256)` column. Call `ensure_schema().await?` once (or run `ddl()` in your migrations). `.with_window(n)` and `.with_table(name)` (a plain lowercase identifier, at most 63 bytes) configure it; the default table is `cratestack_replay_window`. |
| `RedisReplayWindowStore::open(url, key_prefix)` / `::from_client(client, key_prefix, window)` | `cratestack-redis` | One Lua script per counter over two keys that share a hash tag, so replicas racing on one counter cannot both win. |

**The Redis keys never expire.** A TTL would silently reopen the window for a device that is quiet
for a while, so the two keys per device (`{<prefix>:rw:<hex kid>}:h` and `:b`) stay until you
delete them. Delete them when a device key is revoked, and budget for one pair per device ever
enrolled. The in-memory store loses its state on restart instead, and the Postgres row is yours to
delete.

The rule is `WindowState` in `cratestack-core`, which the Redis script and the Postgres statement mirror. Tests: `crates/cratestack-cose/tests/replay_window.rs`,
`crates/cratestack-redis/tests/replay_window.rs` (skips without a Redis).

## Modes

An `EnvelopePolicy` picks a mode per op. `EnvelopeMode` is itself a policy (one mode for every
op), and so is any `Fn(&PolicyRequest<'_>) -> EnvelopeMode`. There is no default.

| Mode | Unsigned request | Signed request |
| --- | --- | --- |
| `Required` | Refused, unsigned `401`. | Opened; response always sealed, except a marked [signed subscription open](#signed-subscriptions-frames-unsigned). |
| `Optional` | Runs. Response sealed only with a valid `Cratestack-Nonce` **and** (the default `ResponseSealPolicy`) an `Accept` naming `application/cose`; otherwise plain. | Opened; response always sealed, except a marked signed subscription open. |
| `UnsignedRequestSealedReply` | Runs only if its reply can be sealed: exactly one valid `Cratestack-Nonce`, an `Accept` naming `application/cose` (and the `ResponseSealPolicy` agreeing), and not a subscription. Otherwise refused with an unsigned `406` **before the handler runs**. | Opened; response always sealed, except a marked signed subscription open. |
| `Off` | Untouched. | Refused, unsigned `415`. |

- **Everything is signed under `Required`**, `GET`, `HEAD` and `DELETE` included: a bodiless
  request seals an empty payload and reaches the router bodiless. A signed `HEAD` still sends
  its COSE message as a request body, to which RFC 9110 gives no semantics: hyper and `reqwest`
  pass it over HTTP/1.1, but an intermediary may drop it (the request then fails, `401`) or
  refuse the request. Prefer `GET` under `Required`.
- **A signed request is always answered sealed**, under `Optional` as under `Required`, with
  its `Accept` forced to `application/cbor`. A verification failure is the `401`, never a
  downgrade to unsigned. There is one exception, in every mode that accepts a signed request
  (`Required`, `Optional` and `UnsignedRequestSealedReply` alike): a verified signed open of a
  subscription marked `@frames(unsigned)` is answered with an unsealed stream, labelled
  `Cratestack-Frames: unsigned`. Any other answer to that open, such as a refusal, is still sealed.
- **Use `UnsignedRequestSealedReply` for "unsigned request allowed, unsigned reply never"**
  (device enrollment, server identity bootstrap). Under `Optional` a request that lacks the nonce
  or the `cose` `Accept` still runs and is answered plain; under this mode the same request is a
  `406` and the handler never runs. Replies are sealed strictly, as under `Required`, a route the
  layer cannot bind fails closed, and a `/rpc/batch` runs under the strictest mode of its frames.
  Added in 0.19.6 (cratestack#1313).
- **An unsigned seal under `Optional` binds the nonce and the payload, not the caller.** It
  proves this server answered this nonce and body, not who asked; do not read it as an
  authenticated exchange.
- **In every mode, a body whose `Content-Type` is `application/cose`** (any case, any
  parameters) is opened and verified, or refused with the `415`. It is never forwarded.
- **A bodiless `OPTIONS`** (a CORS preflight) passes untouched on both transports.

### Per-op policy

A policy sees a `PolicyRequest`: the method, the op (a REST route template such as
`/widgets/{id}`, or an RPC op id such as `procedure.ping`), and two flags. It sees no header,
so no request can talk it into a weaker mode.

```rust
use cratestack::envelope_layer::{EnvelopeMode, PolicyRequest};

let policy = |request: &PolicyRequest<'_>| {
    if request.is_subscription() { EnvelopeMode::Optional } else { EnvelopeMode::Required }
};
```

Annotate the closure's parameter type as above: the builder takes `impl EnvelopePolicy`,
not an `Fn` bound, so the compiler has nothing to infer it from. The same holds for
closure principal mappers and seal policies.

- An RPC subscription is shown with its **bare** op id (`model.Widget.subscribe`) and
  `is_subscription()` set.
- **`/rpc/batch`** runs under the **strictest** mode of `batch` itself and of every frame's
  op (`is_batch_frame()` set, method `POST`), so a batch cannot carry an op its policy would
  refuse unsigned. The frames are read by the body's base `Content-Type` (parameters and case
  ignored).
- `EnvelopePolicy::unresolved_mode()` decides traffic the layer cannot attribute to one op (next
  section). It defaults to `Required`; an `EnvelopeMode` used as the policy answers itself.

## Fail closed

Under a `Required` `unresolved_mode`, a route the router **matched** but the layer cannot bind
is refused with an unsigned `500` instead of passing unsigned. That is what a wrong or
missing mount prefix, `nest_service`, or route-descriptor drift looks like. The response body
is a generic internal error; the server log says `envelope misconfigured` (target
`cratestack`, throttled to once a minute) and names the matched route and the configured
prefix.

- **Hand-written routes** on the same router (`/health`, a `.well-known` path) are listed with
  `.allow_unresolved(["/health"])`, relative to the mount prefix. Plain traffic to them passes;
  a COSE body is still the `415`.
- **Another method on a generated path** is the layer's own `405` with an `Allow` header
  (body code `METHOD_NOT_ALLOWED` on REST, `invalid_argument` on RPC), so a hand-written handler
  for that method cannot run unsigned.
- **An unmatched path** (a `404`) passes through, as does a `Router::fallback` handler, which
  sets no `MatchedPath` and is therefore **not protected**.
- **A closure policy fails closed** by default. `.unresolved_mode(EnvelopeMode::Optional)` (or
  `Off`) is the explicit opt-out: unbindable routes then pass plain, with a warning logged once
  per process, and so does every route when the prefix is wrong. Prefer `allow_unresolved`.
- **A plain batch whose frames the layer cannot read** is refused unless the strictest of
  `batch` and `unresolved_mode` is `Off`: the unsigned `401` under `Required`, an unsigned `400`
  otherwise. A signed batch is opened unless both are `Off` (then the `415`); once opened,
  unreadable frames are a **sealed** `400`, and a batch whose every answer is `Off` is the
  unsigned `415`.
- **`/rpc/{op_id}`** never binds an op id that is `batch`, contains `/` or has no `.`, checked
  on the decoded value (so `/rpc/%62atch` is caught): a COSE body there is the `415`.

## What is bound

The external AAD, which both sides rebuild and nobody sends, binds:

- the audience, the method, and the route: the REST route template the schema declares, or the
  RPC op id (`batch` for `/rpc/batch`, `subscribe/<op id>` for a subscription);
- every matched path parameter, a parameterised mount's (`nest("/t/{tenant}", ..)`) included,
  so a request signed for tenant `a` cannot be replayed at tenant `b`;
- the query in `canonical_query` form: distinct keys bind alike in any order, but one key's
  repeated values keep their order (`?tag=a&tag=b` is not `?tag=b&tag=a`). An RPC call binds its
  query too; generated RPC clients send none, and a client that adds one (a cache-buster) must
  bind it;
- the **op contract digest** and the payload media type: the request's own type on a request, the
  response's own type on a response, `application/cbor` unless the peers negotiated another (see
  [Payload media types](#payload-media-types)). The digest is the
  called op's (`OP_CONTRACTS` on the client, `ACCEPTED_CONTRACTS` on the server; a signed
  `/rpc/batch` binds the whole-contract `CLIENT_CONTRACT_SHA256_BYTES`). The client names the
  digest it used in the **unbound** `Cratestack-Contract` header (see
  [Evolving a schema under signed clients](#evolving-a-schema-under-signed-clients));
- **`bound_headers`**: `Idempotency-Key` and `If-Match` **exactly as sent** (UTF-8, untrimmed),
  or null. A proxy that strips the key from a re-sealed retry (so it would run twice) or
  alters `If-Match` breaks the signature. A request sending either header twice, or a value that
  is not UTF-8, is refused with an unsigned `400`;
- for a response: the request digest (SHA-256 of the request's exact COSE bytes, or for an
  unsigned `Optional` request, of its nonce and payload) and the status.

**Response headers are not authenticated**: `ETag`, `Retry-After`, `Location` and the rest can be
altered in transit. Don't base a security decision on one.

## What the router sees

An opened request reaches the router as the plain request it wraps: the payload with the type
it was sealed under as `Content-Type` (no `Content-Type` for an empty payload) and the negotiated
response types as `Accept`. Both are `application/cbor` unless the client named another type (see
[Payload media types](#payload-media-types)); the layer's own `Cratestack-Payload-*` headers are
removed before the router sees the request.

- The `AuthProvider` authenticates **that payload**. A client that also sends
  `Authorization: Signature` signs the payload, not the COSE bytes.
- The layer inserts `cratestack_core::VerifiedSigner` (visible to the `AuthProvider` in
  `RequestContext::extensions`), and generated handlers record it on the context
  (`ctx.verified_signer()`). It is a **fact, not an authentication**: identity stays the
  `AuthProvider`'s decision, unless you wrap the provider in
  [`CoseAuthProvider`](#authenticate-a-signer) *(Since 0.16.0, [cratestack#1077](https://github.com/cratestack/cratestack/issues/1077).)*
- The layer inserts `VerifiedPrincipal`, which the rate limiter and the idempotency layer key
  on (`princ:<sha256>`); see [Idempotency](./idempotency#principal-scoping) and
  [Rate limiting](./rate-limiting#key-function).

## The request a header signer signs

*(Since 0.17.1, [cratestack#1243](https://github.com/cratestack/cratestack/issues/1243), [ADR 0021](/internals/auth-seam-adr) §3.)*
The COSE layer above binds its own AAD. A signature that your `AuthProvider` verifies instead (an
`Authorization: Signature` header, a device signature, a DPoP proof) covers the **canonical request**
the provider is handed as `RequestContext`, and a client signs the same thing:

| Call | Method | Path | Body |
|---|---|---|---|
| REST procedure | `POST` | the declared route, e.g. `/$procs/whoAmI` | the wire bytes |
| REST model | the route's method | the declared route, with the decoded `/<id>` | the wire bytes, or empty |
| RPC unary | `POST` | `/rpc/<op_id>` | the raw frame bytes |
| RPC batch | `POST` | `/rpc/batch` | the whole batch body, verified once |

**A mount prefix is never part of it.** A router nested under `/api` hands the provider `/rpc/<op_id>`,
so a client signs its request path minus its base URL's path. Behind the COSE layer the body is the
opened payload. The full table (query, SSE, MCP, sync) is in
[What the provider is given](/guides/auth-provider#what-the-provider-is-given), and
`cratestack-auth-conformance` checks a provider against it
([the conformance kit](/guides/auth-provider#testing-a-provider-the-conformance-kit)).

## Authenticate a signer

A signed client sends no `Authorization` header, so your header `AuthProvider` has nothing to
authenticate and the request stays anonymous. `CoseAuthProvider` closes that gap *(since 0.16.0,
cratestack#1077)*. It wraps the header provider and, when the header path gives no identity, asks
the registries whether they still hold the verified signer's key. Depend on `cratestack-cose` with
`features = ["auth"]`, and on `cratestack-auth`, which owns `DeviceKeyResolver`. Pass the wrapped
provider to the generated router in place of the header provider:

```rust
use cratestack_cose::auth::CoseAuthProvider;

let provider = CoseAuthProvider::new(header_provider, device_registry) // Arc<dyn DeviceKeyResolver>
    .with_service_keys(service_registry)  // Arc<dyn CoseVerifierResolver>, e.g. RegistryVerifierResolver
    .authenticate_devices(true);          // off by default
```

The rules run in this order:

1. Your header provider runs first. An identity it returns wins, and the registries are not asked.
   An error from it is returned as is: a header the provider refuses is never replaced by the
   signer. A header it accepts but maps to anonymous is not a refusal, and the signer supersedes it.
2. With no verified signer, the answer is the header provider's. The signer is read only from the
   request's in-process extensions, never from a header or body, so a client cannot fake one.
3. A verified signer is matched by its **full thumbprint**; the 8-byte `kid` is only a prefix. The
   service registry is asked first, then the device registry, which is asked only when device
   authentication is on. A key that is unknown or revoked is anonymous, not an error, so policy
   refuses it as it refuses any anonymous caller. A failure of a registry that is asked is a `500`,
   so an outage is not mistaken for an unknown key. Unlike `cratestack-auth`'s verifier, which
   treats a JWKS/service error as a miss, a service-registry error here is not a miss: it fails the
   request, including for a device signer, even with the gate off (the service registry is asked
   first). This fails closed.

*(Since 0.17.1, [cratestack#1243](https://github.com/cratestack/cratestack/issues/1243).)* These are
the rules of a [first-success chain](./auth-provider#composing-providers): `CoseAuthProvider` is now
`first_success(header_provider).or(CoseSignerProvider)`, and `CoseSignerProvider` (the verified
signer alone, with the same `authenticate_devices` and `with_service_keys` options) is public, so you
can put the signer in a chain of your own, for instance after an OAuth provider and a device-signature
provider. Its credential is present exactly when the envelope layer recorded a verified signer.

The principal is `cose:<thumbprint>` with the default prefix, the same id the envelope's
`ThumbprintPrincipal` charges the signer to. The context carries `kind` (`service` or `device`),
`thumbprint` (bare lowercase hex) and `alg` (the COSE algorithm id).

**Device keys are off by default.** A device key proves a device, not a user. With the gate off, an
enrolled device signer is anonymous, and the device registry is not consulted (a failing service
registry still errors, as above). A service key authenticates either way.

::: warning
`with_service_keys` must hold service keys only; a device key placed there authenticates as a
service whatever the gate. The service registry is asked first and ignores
`authenticate_devices`, so passing it a resolver that also holds device keys (for example the same
`RegistryVerifierResolver` the envelope verifies with, where devices enrol) makes every enrolled
device a `kind: service` caller with the gate off.
:::

**Security.** With `authenticate_devices(true)`, any request sealed by an enrolled device key is
authenticated, with no user (no `id_jwt`), on every method, whatever the header provider's
`TransportCallerMode`. `auth() != null` then means "holds an enrolled device or service key", and
revoking the key, not token expiry, is what bounds access. Turn the gate on only where device
enrolment is itself gated. A rule that needs a signed-in user cannot rely on `auth() != null` alone.

Two more limits:

- Under `Required`, the envelope does not bind a header identity to the signer. When the header
  provider authenticates, its identity wins, so one device can act as the user named in another
  device's header.
- An ESP256 or WebCrypto device key authenticates only through the service registry (as `kind`
  `service`), because `DeviceKeyResolver` is Ed25519-only.

## Payload media types

::: info
Since CrateStack 0.15.4 ([cratestack#1168](https://github.com/cratestack/cratestack/issues/1168)).
:::

The payload inside a seal is CBOR unless the client says otherwise, so a service whose public
payloads are not CBOR (a Stripe-shaped API: form-encoded requests, JSON responses) can move to
signed requests without changing them. Two **unbound selector headers**, the same pattern as
`Cratestack-Contract`, carry the choice:

| Header | On | Value | Absent means |
|---|---|---|---|
| `Cratestack-Payload-Type` | a request | the type of the sealed request payload | `application/cbor` |
| `Cratestack-Payload-Type` | a sealed response | the type of the sealed response payload (the layer always sends it) | `application/cbor` |
| `Cratestack-Payload-Accept` | a request | the response types the client reads, in order of preference, joined by `", "` | `application/cbor` |

A type is a lowercase `type/subtype` of RFC 9110 token characters, with no parameters, no `q` and
no wildcard, at most 127 bytes; an accept list is one to eight distinct types. Nothing is
normalised, so a client and a server cannot disagree about a spelling.

**Nothing about the wire changes for a peer that does not use this.** The COSE message and the
binding version (2) are the same: the type was already element 8 of the AAD. A request binding
names the request payload's type; a **response binding names the response payload's own type**,
which need not be the request's (form in, JSON out). A message that names no type is
byte-identical to 0.15.3's, so a 0.15.3 client and a 0.15.4 layer interoperate.

**The headers select, the AAD authenticates.** A request header that lies about the payload
makes the AAD the layer rebuilds differ from the client's, so the signature fails with the coarse
unsigned `401`. A response whose `Cratestack-Payload-Type` lies fails the client's verification
(`Unverified`).

### Opting in

```rust
let layer = cratestack_schema::axum::envelope_layer(envelope, EnvelopeMode::Required, "payments")
    .payload_media_types(
        ["application/cbor", "application/x-www-form-urlencoded"], // what a client may seal
        ["application/cbor", "application/json"],                  // what the layer may seal back
    )
    .build()?;
```

The default is `application/cbor` for both, so a layer that never calls
`payload_media_types` changes nothing. What an **op** allows is that set intersected with the
types its route declares: `RestBindingResolver` reads each descriptor's
`capabilities.request_types` / `response_types` (the generated routes declare CBOR and JSON; a
hand-written service builds its own static table of `RouteTransportDescriptor`s), and
`RpcBindingResolver` the RPC binding's CBOR and JSON. A custom `BindingResolver` narrows a route
with `ResolvedRoute::with_payload_types(request, response)`, and sets none otherwise.
`/rpc/batch` stays CBOR both ways.

`build()` refuses a type outside the grammar, one that may never be sealed
(`application/cose*`, `application/cbor-seq`, `text/event-stream`, `multipart/*`), an empty request
set, and a response set with neither `application/cbor` nor `application/json` (the layer's own
errors are sealed in one of them).

### What happens to a request

All of these are decided from the headers alone, **before any key is looked up, any signature
checked or any nonce spent**, and go out unsigned like the other pre-verification refusals:

| The request | The answer |
|---|---|
| a selector header sent twice, or malformed | `400` |
| a request type the op does not allow | `415`, code `payload_type_unsupported` (REST `PAYLOAD_TYPE_UNSUPPORTED`) |
| no type in `Cratestack-Payload-Accept` that the op can answer in (and write an error in: CBOR or JSON) | `406`, code `payload_type_not_acceptable` (REST `PAYLOAD_TYPE_NOT_ACCEPTABLE`) |
| the header names type A, the payload is sealed under B | the coarse `401` |

What the router answers is sealed under the type it labelled the response with, when that type
was negotiated (parameters such as `charset=utf-8` are ignored). A **success** in any other type
is a sealed `500`. An **error** in any other type (axum's own `413`, a `text/plain` fallback) is
re-encoded in the transport's error shape, in the client's first choice of CBOR or JSON, and
sealed; the layer's own sealed errors use that choice too. A service's own JSON error envelope
(Stripe's `{"error": {...}}`) is in a negotiated type, so it is sealed as it is.

An unsigned, nonce-bound request under `Optional` negotiates its response type the same way
(its request payload is not sealed, so only `Cratestack-Payload-Accept` is read).

### Compact wire keys under a seal

*(Since 0.18.0.)* [Compact field keys](./payload-size) are a payload type like any other here:
`application/vnd.cratestack.compact+cbor` (and `+json`) is sealed and bound in the AAD with the op
contract digest, which fixes the key table. List the compact types in `payload_media_types` for
requests **and** responses, together. A route permits a compact type exactly when it declares the
plain one, so the generated routes need nothing else; `/rpc/batch` stays CBOR.

A Rust client with `with_envelope` and `with_compact_keys` negotiates per op, as it does unsealed:
it puts the compact types first in `Cratestack-Payload-Accept`, seals its request compact only
after that op has answered compact once, and goes back to named after an unsigned `415` (that one
call fails; it is not retried). The TypeScript client does the same *(since 0.19.4)*. A layer that never lists the compact types answers named, so the
client never sends it a body it cannot read. Signed streams stay plain: no `+cbor-seq` type is
sealable, and a chain-mode stream (`application/vnd.cratestack.cose-seq+cbor-seq`) is not sealed as one message either; see [Signed streams](#signed-streams-chain-mode).

A runnable server and client pair is in
[`examples/signed-compact`](https://github.com/cratestack/cratestack/tree/main/examples/signed-compact).

## Errors

The layer's **own refusals go out unsigned**: they are decided before (or instead of) a
verified request, and a replayed request must not earn a signed answer. **Everything else a
signed request gets back is sealed**, errors included.

| Response | Signed? | When |
| --- | --- | --- |
| `401` | unsigned | Unsigned under `Required`; any verification failure (bad signature, wrong binding, replay, unknown key); the principal mapper returned `Unauthorized`. Always the same coarse answer. |
| `426` | unsigned | The request's `Cratestack-Contract` header names a digest the server does not accept for this op: its wire shape changed since the client was built. Body `contract_unsupported` (REST `CONTRACT_UNSUPPORTED`). Answered before any key is looked up; see [Evolving a schema under signed clients](#evolving-a-schema-under-signed-clients). Deliberately sent without `Upgrade`: RFC 9110 §15.5.22 asks for one, but `Upgrade` is connection-specific (§7.8), forbidden on HTTP/2 (RFC 9113 §8.2.2) and stripped by proxies, and no protocol token names an op contract; 426 is kept because every other 4xx already means something else here. |
| `415` | unsigned | A COSE body under `Off`, or anywhere the layer binds no op (an unmatched path, an allow-listed or unbindable route, a malformed `/rpc/{op_id}`); a signed batch whose every answer is `Off`. |
| `415` | unsigned | A `Cratestack-Payload-Type` the op does not allow (code `payload_type_unsupported`); see [Payload media types](#payload-media-types). |
| `406` | unsigned | No type in `Cratestack-Payload-Accept` that the op can answer in (code `payload_type_not_acceptable`). |
| `400` | unsigned | A bound header, `Cratestack-Contract` or a payload-type selector sent twice or malformed; a bound header not UTF-8; a body that failed to arrive; an unreadable plain batch (not under `Required`). |
| `413` | unsigned | The body exceeds the layer's `max_body_bytes`. |
| `405` | unsigned | Another method on a generated path, under a `Required` `unresolved_mode`. |
| `500` | unsigned | `envelope misconfigured` (a route the contract table has no row for included, which a custom resolver fixes with `ResolvedRoute::with_contract_key`); a key-resolver, nonce-store or signer outage; an envelope that labels its seal as a non-envelope type. The detail is only logged. |
| handler errors, `409`, `412`, `422`, `429` | **sealed** | Anything the router answers for a bound op: a handler's `404` or `403`, the rate limiter's `429`, the idempotency layer's `409`/`412`/`422`, the RPC router's `404` for a well-formed unknown op id. An error in a type the request did not negotiate (axum's own `413`, a `text/plain` fallback) is re-encoded as the transport's error, in CBOR or JSON, first. A plain request to an unmatched path gets the router's plain `404`. |
| `406` | **sealed** | A signed request to an RPC subscription **not marked** `@frames(unsigned)` (before its handler runs), or any other response a signed request would get as a stream. A signed open of a marked subscription that names no stream `Accept`, or a sealed `HEAD` on a subscription, is the same `406`; see [Signed subscriptions](#signed-subscriptions-frames-unsigned) *(since 0.20.4)*. |
| `400` | **sealed** | A signed `/rpc/batch` whose frames cannot be read once opened. |
| `500` | **sealed** | A success to a signed request in a payload type it did not negotiate (CBOR unless the client named another); a response over `MAX_RESPONSE_REBUFFER_BYTES`; the principal mapper failed (other than `Unauthorized`) or returned `""`. |

## Extension points

Each mechanism is a trait with the decided default installed by the builder:

| Trait | Default | Replace it to |
| --- | --- | --- |
| `ServerEnvelope` | `CoseEnvelope` (feature `cose`) | put another verifier/signer behind the layer (a KMS/HSM one; the Sign1 + Mac0 composite is [`CompositeEnvelope`](#sign1-devices-and-mac0-services-on-one-router), unreleased on main (after 0.24.0)). For COSE keys in a KMS, a custom `CoseSigner` / `CoseVerifierResolver` on `CoseEnvelope` is usually less work. |
| `EnvelopePolicy` | none (required) | pick a mode per op. |
| `BindingResolver` | `RestBindingResolver` / `RpcBindingResolver` | bind a router mounted in a way they cannot see through; returns a `Resolution` (`Op`, `NotAnOp`, `MethodNotAllowed`, `Unresolved`). |
| `PrincipalMapper` | `ThumbprintPrincipal` (`cose:<hex thumbprint>`) | charge a signer to something coarser (its owner, its tenant). Async and fallible. |
| `ResponseSealPolicy` | `AcceptNamesEnvelope` | decide, under `Optional`, which nonce-bound unsigned responses are sealed. |

`ServerEnvelope::open_request` returns an `OpenedRequest` carrying an opaque per-request
`SealContext`, which the layer hands back, untouched, to the same request's `seal_response`;
that returns `Sealed { body, media_type }`, so a composite can answer Mac0 with Mac0.
`ServerEnvelope` is also implemented for `Arc<T>` (which forwards `seal_response_shared` too),
and `envelope_layer::async_trait` is re-exported for implementing it.

### Sealing without copying the payload: `seal_response_shared`

*(Unreleased on main, [cratestack#1527](https://github.com/cratestack/cratestack/pull/1527), closes [cratestack#1076](https://github.com/cratestack/cratestack/issues/1076).)*
The layer no longer calls `seal_response` to seal a response. It calls
`ServerEnvelope::seal_response_shared(payload: Bytes, bind, context)`, which returns
`SealedChunks`: the message as `head ‖ payload ‖ tail` and its media type. The middle chunk is the
handler's own `Bytes`, so the payload is not copied into the sealed message. The layer sends the
three chunks as one body of exact length and sets `Content-Length` from their sum (it used to
remove the header). **The bytes on the wire are unchanged**: joined, the chunks are byte for byte
what `seal_response` returns, for every algorithm and payload size, and a client needs no change.

- **The default** calls `seal_response` and returns its result as one chunk (`SealedChunks`
  implements `From<Sealed>`). An existing `ServerEnvelope` keeps working with no edit; it just
  keeps the one copy it always had.
- **`CoseEnvelope` overrides it** with the zero-copy path. Underneath is
  `CoseEnvelope::seal_response_parts(&Bytes, &Binding)`, which returns `cratestack::cose::SealedParts`:
  `head()` and `tail()` (the signature) are built, the payload is only read to sign it, and
  `to_bytes(payload)` joins the three into one buffer when you need contiguous bytes (that join is
  the copy the parts avoid).
- **A wrapper falls back to the copying path.** A custom `ServerEnvelope` that implements
  `seal_response` and not `seal_response_shared`, such as the `Audited` wrapper below, inherits the
  default: its `seal_response` runs, the payload is copied once, and the response is correct and
  identical on the wire. Forward `seal_response_shared` to the inner envelope to keep the saving.
- **If you forward it, the layer no longer runs your `seal_response`.** The layer calls only
  `seal_response_shared`, and a forwarding override reaches the inner envelope directly. Put any
  per-response work (an audit line, a metric) in the override too, or leave the default in place.
- **An override must join to the same bytes.** The trait's contract is that the chunks, joined, equal
  what `seal_response` would return. A client verifies the joined message, so a different one is a
  failed signature, not a faster path.

**Wrapping `CoseEnvelope`?** Delegate through the trait's full path.
`CoseEnvelope` also has inherent, typed `open_request` / `seal_response` methods, and
method-call syntax picks those, so `self.inner.open_request(body, bind)` does not type-check:

```rust
use bytes::Bytes;
use cratestack::envelope_layer::{OpenedRequest, SealContext, Sealed, SealedChunks, ServerEnvelope, async_trait};
use cratestack::{Binding, CratestackError};
use cratestack::cose::CoseEnvelope;

struct Audited { inner: CoseEnvelope }

#[async_trait]
impl ServerEnvelope for Audited {
    fn media_type(&self) -> &'static str {
        ServerEnvelope::media_type(&self.inner)
    }

    async fn open_request(&self, body: Bytes, bind: &Binding<'_>) -> Result<OpenedRequest, CratestackError> {
        ServerEnvelope::open_request(&self.inner, body, bind).await
    }

    async fn seal_response(
        &self,
        payload: &[u8],
        bind: &Binding<'_>,
        context: &SealContext,
    ) -> Result<Sealed, CratestackError> {
        ServerEnvelope::seal_response(&self.inner, payload, bind, context).await
    }

    // Optional. Leave it out and the default seals through `seal_response`
    // above, with one payload copy. Forward it to keep the zero-copy path,
    // and do any per-response work here as well: the layer calls this method.
    async fn seal_response_shared(
        &self,
        payload: Bytes,
        bind: &Binding<'_>,
        context: &SealContext,
    ) -> Result<SealedChunks, CratestackError> {
        ServerEnvelope::seal_response_shared(&self.inner, payload, bind, context).await
    }
}
```

A synchronous principal mapper is a closure, and the default's prefix is configurable:

```rust
use cratestack::envelope_layer::{ThumbprintPrincipal, VerifiedRequest};

let builder = builder.principal_mapper(ThumbprintPrincipal::with_prefix("device:"));
// or
let builder = builder.principal_mapper(|v: &VerifiedRequest<'_>| {
    Ok(format!("owner:{}", lookup_owner(v.signer().thumbprint())))
});
```

A mapper's `Err(CratestackError::Unauthorized(_))` (a revoked device) is the unsigned `401`;
any other error is a sealed `500`. Pick a prefix no other source of `VerifiedPrincipal` in the
application uses: the rate limiter and the idempotency layer see only the string.

### What the layer enforces whatever a plug-in does

- A request with an `application/cose` body (or one the envelope claims) is opened and verified
  before anything else sees it, or refused with the `415`, whatever the policy says.
- Under `Required`, no unsigned request reaches the router and no response to a signed request
  goes out plain; one the layer cannot seal is replaced by a sealed error.
- Every verification failure is the same coarse, unsigned `401`; any other envelope error is a
  `500` whose detail is only logged.
- The `PrincipalMapper` only ever sees a `VerifiedRequest`, which has no public constructor. An
  empty principal is refused (a sealed `500`).
- The resolver and the policy are consulted once per request, and the response binding reuses
  the values the request was opened against, so no plug-in can make the two disagree.
- A `Sealed` whose media type is not `application/cose` or one the envelope claims is never
  sent.

## The Rust client

Turn on the `cose` feature of the facade the client crate uses (`cratestack-client`,
`cratestack-pg` or `cratestack-api`; it is off by default and pulls `cratestack-cose`, never
`axum`), build a client-role `CoseEnvelope`, and give it to the client:

```rust
use std::sync::Arc;
use cratestack::client_rust::{CborCodec, ClientConfig, ClientEnvelope, CratestackClient};
use cratestack::cose::{CoseEnvelope, CoseMode, Ed25519Signer, StaticVerifierResolver};

// Our signing key, and the server key we pinned at enrolment.
let envelope = CoseEnvelope::client(
    CoseMode::Sign1,
    Arc::new(our_signer),
    Arc::new(StaticVerifierResolver::new().with_key(server_verify_key)),
)
.build()?;

let runtime = CratestackClient::new(ClientConfig::new(base_url), CborCodec)
    // "payments" is the server's configured audience, never its host name.
    .with_envelope(ClientEnvelope::new(envelope, "payments")?)?;
let client = cratestack_schema::client::Client::new(runtime); // REST or RPC alike
```

A client with an envelope is a `Required` client. Every request is sealed (a bodiless one seals
an empty payload), every response must be a sealed answer to that request, and nothing falls back
to plain:

| The response | The call returns |
|---|---|
| Sealed for this request, route, status and headers | the decoded value, or the usual `Remote` error for a sealed error |
| Sealed, but for another request, or with its status or a bound header changed | `ClientError::Envelope(EnvelopeError::Unverified)` |
| Not sealed at all, whatever the status: a proxy stripped the seal, or the layer refused the request (a wrong audience or a wire shape mismatch is an unsigned `401`) | `EnvelopeError::Unsigned { status }`, and the body is never read (bar the `426` below) |
| The unsigned `426` whose body code is `contract_unsupported` (REST `CONTRACT_UNSUPPORTED`): the server no longer accepts this client's wire shape for the op | `EnvelopeError::ContractUnsupported { op }` (`op` is `METHOD /template` on REST, the op id on RPC). The body is read only for that code, which is unauthenticated. **Unsigned, so a hint and never proof**: offer "update the app" for that feature, and know that other ops are unaffected. A `426` with any other code (a proxy that requires TLS or h2, say) is `EnvelopeError::Unsigned { status: 426 }` |
| Sealed under a payload type the call did not ask for (`Cratestack-Payload-Type`, absent meaning CBOR, is not among the types the codec lists) | `EnvelopeError::UnexpectedPayloadType { got }`, and the body is never opened, let alone decoded |
| A streamed call (`*_streamed`, `call_streaming`) with a Mac0 envelope or a non-CBOR codec, or a subscription that cannot be opened signed (see [Signed subscriptions](#from-the-rust-client)) | `EnvelopeError::StreamsUnsupported`, before anything is sent. A `@stream` procedure called through `post_list` is sealed and works, as one buffered array. *(Unreleased on main (after 0.24.0).)* With a Sign1 envelope a streamed call is no longer refused: it asks for a chain and verifies it ([Reading a signed stream](#reading-a-signed-stream-from-the-rust-client)). Through 0.24.0 every envelope refused it |
| A subscription marked `@frames(unsigned)` *(since 0.20.4)* | opened sealed, then the plain stream is read ([below](#from-the-rust-client)). An answer that is not the unsigned stream asked for is `EnvelopeError::UnsignedFramesRefused` |

The generated code tells the client which route each call is for, so a REST call binds the
template (`/widgets/{id}`) and the values (`7`), and an RPC call its op id (`batch` for
`/rpc/batch`). It also hands over the schema's `OP_CONTRACTS` (`with_contracts`), so each call binds
the digest of its own op and names it in the `Cratestack-Contract` header; a call to an op the
table lacks is a `BadInput` and is never sent. A hand-built client of one op pins its digest with
`with_contract_sha`. `Idempotency-Key` and `If-Match` are bound as you pass them. A request authorizer
still runs, over the plain payload with the codec's `Content-Type`, which is what the
server's `AuthProvider` sees once it has opened the seal.

**Codecs other than CBOR.** The codec's `CONTENT_TYPE` is the type of every sealed request, and
`HttpClientCodec::payload_accept` (default: the same type) the types it reads back, so a
`JsonCodec` client can take an envelope, and so can a hand-written form-in/JSON-out codec that
overrides `payload_accept`. CBOR sends nothing extra; any other type travels in
`Cratestack-Payload-Type` / `Cratestack-Payload-Accept` and needs a layer that opted in
([Payload media types](#payload-media-types)). `with_envelope` refuses (`BadInput`) a codec whose
type can never be sealed, and a sealed `/rpc/batch` over a non-CBOR codec is `BadInput`, never
sent.

### Sealing a call you send yourself

`ClientEnvelope::seal_call` is the sealing the generated clients run on, for a caller that does
its own HTTP (a Node SDK over wasm, a hand-written adapter):

```rust
let route = RouteRef::new("/v1/charges", &[]);
let sealed = envelope
    .seal_call(
        SealCall::new("POST", route, contract_sha) // the op's digest, e.g. from OP_CONTRACTS
            .payload(b"amount=1500&currency=xaf", "application/x-www-form-urlencoded")
            .accept("application/json")
            .idempotency_key("idem-1"),
    )
    .await?;

let mut request = http.post(url).body(sealed.body.clone());
for (name, value) in &sealed.headers {
    request = request.header(name, value); // Content-Type, Accept, Cratestack-*, bound headers
}
let response = request.send().await?;
let (status, headers) = (response.status().as_u16(), response.headers().clone());
let opened = sealed.pending.open(status, &headers, response.bytes().await?).await?;
// opened.payload_type, opened.body: verified, and a type the call asked for
```

`SealedCall::headers` holds every header the seal depends on; send them as given and add
anything else (an `Authorization`-style header, a tracing id) yourself. `PendingResponse::open`
returns `EnvelopeError::Unsigned` for an unsealed answer, `UnexpectedPayloadType` for a type the
call did not ask for, and `Unverified` for a failed verification. The same bad-input rules apply as
for a generated call: a payload or accept type that cannot be sealed, a bound header with
surrounding whitespace, and a non-CBOR `/rpc/batch` are `BadInput`, and nothing is signed.

**Redirects are never followed.** A sealed request is bound to one route: a `303` would turn it
into a plain authenticated `GET` at a path the proxy chose, a `307` would re-send the sealed bytes
to another `Location`. `CratestackClient::new` builds its `reqwest::Client` with
`redirect::Policy::none()`, so a redirect is an unsigned answer (`Unsigned { status: 303 }`). A
client you supply with `with_http_client` or `with_middleware_client` **must not follow redirects
either**; if it does, the answer from a URL other than the sealed one is `Unverified`, which
catches the plain `GET`, but not a hop that already received the sealed bytes.

**On `wasm32` (a browser) the redirect is followed for you.** `fetch` follows it before the client
sees the response, and reqwest 0.13's wasm client cannot set `redirect: "error"`. The client then
detects the redirect (`Unverified`) only after the redirected request was sent, so the sealed bytes
have already reached the `Location`. Keep redirecting hops out of the path of a browser client.

**A router mounted under path parameters.** When the server nests the router under a prefix with
parameters (`Router::nest("/t/{tenant}", ..)` and `.mount_prefix("/t/{tenant}")` on the layer), the
seal binds those values ahead of the route's own, so a request signed for one tenant cannot be
replayed at another. Name them on the envelope, in order, with
`ClientEnvelope::with_mount_params(vec!["acme".into()])`, and put the mount in the base URL. Wrong
or missing values fail verification (an unsigned `401`). A plain prefix such as `/api` has no
parameters and needs nothing.

**Response headers are not signed.** `ETag`, `Retry-After` and `Idempotency-Replayed` come from
the transport and reach you as the proxy sent them; the seal covers the status and the payload.
Read a version from the payload when it must be trustworthy. `Idempotency-Key` and `If-Match`
must each be given once, without leading or trailing whitespace; the client refuses anything else
locally (`BadInput`), since a hop may fold or trim it.

**Retries.** Do not put a stock retry layer (`RetryTransientMiddleware`) in front of a sealed
client: it ignores the idempotency marker and replays the sealed bytes, which the server refuses.

**A key in a platform keystore.** Android Keystore and iOS `SecKey` sign through an async call
and answer with a DER signature. `ExternalSigner::esp256` takes the public key and an async
callback that receives the full to-be-signed bytes (the keystore hashes them itself, as
`SHA256withECDSA`), works out the `kid` from the key, and converts a DER answer to the 64-byte
form the envelope needs; a raw `r || s` answer is accepted too. `ExternalSigner::ed25519(&public_key, sign)`
is the same for an Ed25519 key that cannot leave its store (a Node `KeyObject`, a KMS): the callback
signs the whole to-be-signed bytes (pure Ed25519) and returns the 64-byte signature:

```rust
let signer = ExternalSigner::esp256(&public_key_sec1, move |tbs| {
    let keystore = keystore.clone();
    async move { keystore.sign(tbs).await } // DER or raw, as the keystore returns it
})?;
```

On `wasm32-unknown-unknown` the signer and its future need not be `Send` (a `JsFuture` is
not): `CoseSigner` and `CoseVerifierResolver` follow `RequestAuthorizer`'s target split.
A signer that builds for both targets uses
`#[cfg_attr(not(target_arch = "wasm32"), async_trait::async_trait)]` and
`#[cfg_attr(target_arch = "wasm32", async_trait::async_trait(?Send))]`.

**Retries.** Each sealed request carries a fresh `cti`, and the server answers a replayed one
with an unsigned `401`. So the client marks sealed requests non-idempotent for
`reqwest-middleware` (`RequestIdempotency::new(false)`, whatever the method), and a retry layer
has to send the call again through the client, which reseals it, instead of replaying the
bytes. The [offline queue](#the-offline-queue) is the one exception: it
replays bytes sealed under a counter, which only a `window` server accepts.

**The FFI runtime.** `RuntimeHandle::with_envelope(config, envelope, contracts)` (the generated `OP_CONTRACTS`) takes the
envelope out of band, because keys cannot travel in `RuntimeConfigWire`; the config names it with
`RuntimeEnvelopeConfig::CoseSign1` or `CoseMac0`, and `RuntimeHandle::new` refuses those with a
`BadInput` that says so. A raw request over the bridge must be an RPC one (`/rpc/{op_id}` or
`/rpc/batch`): a raw REST path carries no route template to bind. A failure reaches the host as
one of the existing error codes with an `envelope_*` `remote_code`
(`envelope_unsigned`, `envelope_contract_unsupported` (with HTTP status `426`),
`envelope_unverified`, `envelope_seal`, `envelope_open`, `envelope_unexpected_payload_type`,
`envelope_streams_unsupported`, `envelope_unsigned_frames_refused` *(since 0.20.4)*).

**The Flutter runtime** *(unreleased on main (after 0.24.0), [cratestack#1551](https://github.com/cratestack/cratestack/pull/1551), refs [#1011](https://github.com/cratestack/cratestack/issues/1011))*. `cratestack-client-flutter` (feature `cose`) has `FlutterRuntime::with_envelope(config, &FlutterClientEnvelope, OP_CONTRACTS)`, which hands the envelope to `RuntimeHandle::with_envelope`, so one implementation seals. A signed unary call works in Sign1 and Mac0; `FlutterRuntimeEnvelope` gains `CoseMac0`. The config must name the envelope's mode, the codec must be CBOR and raw requests must be RPC ones, else `BadInput`. `FlutterRuntime::new` still refuses a config that names an envelope, with a `BadInput` that points at `with_envelope`. **A stream under an envelope is refused** as `envelope_streams_unsupported` until [#1009](https://github.com/cratestack/cratestack/issues/1009). Test: `crates/cratestack-client-flutter/tests/cose_runtime.rs` (the live round trip needs the `cose_roundtrip_server` example; `just cbor-verify-package` builds it).

### The offline queue

::: warning
**Unreleased on main (after 0.24.0)**, [cratestack#1550](https://github.com/cratestack/cratestack/pull/1550)
(refs [#1015](https://github.com/cratestack/cratestack/issues/1015), ADR 0006 sections 5 and 7).
**Rust client and the SQLite store only.** There is no TypeScript, Dart, Redis or JSON-file queue, and
**flush does not verify the server's answer**: the signature of a reply is not checked, because the
request digest and binding it would need are not persisted. Upload over `/rpc/batch` and the
idempotency-key retry path are not built.
:::

A mutation made offline must be sealed when the user makes it, not when the network returns:
the signature then carries the time of the action, and a server in [`window` mode](#device-counters-window-replay-mode)
accepts it however long it waited. `OfflineQueue` (feature `cose` of the Rust client) does that.

```rust
use std::sync::Arc;

use cratestack::client_rust::{OfflineQueue, RouteRef, SealCall};
use cratestack_client_store_sqlite::SqliteStateStore;

// `envelope` is a `ClientEnvelope` that signs with the device key.
let store = Arc::new(SqliteStateStore::open("device.sqlite")?);
let queue = OfflineQueue::new(envelope, store);

// Offline: seal now with the next counter, persist the bytes and the counter together.
let call = SealCall::new("POST", RouteRef::new("/charges", &[]), contract_sha)
    .payload(&body, "application/cbor");
let counter = queue.enqueue(call, "https://api.example.com/charges").await?;

// Online: replay the stored bytes in counter order.
let report = queue.flush(&reqwest::Client::new()).await?;
// report.delivered: Vec<u32>, report.rejected: Vec<Rejection { counter, status }>,
// report.stopped: Option<FlushStop { counter, reason }>
```

- **Counter and bytes in one write.** The counter lives in the store (`OfflineQueueStore::last_counter`),
  never in memory, and `OfflineQueueStore::enqueue` advances it and stores the item in one
  transaction. A crash leaves both or neither, so a counter is never reissued after its bytes were
  handed out. If another writer takes the counter meanwhile, `enqueue` seals again under the new one
  (a bounded number of times, then a `ClientError::State`). Purging delivered items never lowers the
  counter.
- **Nothing is re-signed at upload.** `flush` sends the stored bytes unchanged, in ascending counter
  order, with the headers the seal depends on, so a retry resends identical bytes.
- **What a status means.** `2xx` is delivered. A `401` (the one answer a `window` server gives to a
  replay, a counter below the window or a bad signature) or any other `4xx` except `408` and `429` marks
  the item rejected, lists it in `FlushReport::rejected` and is never retried; the flush goes on. A
  transport error, `408`, `429` or `5xx` stops the flush (`FlushReport::stopped`) and leaves the item
  pending.
- **The URL is fixed at enqueue.** The sealed message binds the route, so the item is sent to the URL it
  was sealed for.
- **The envelope must sign with the device key**, since its `kid` names the counter the server tracks.

The SQLite store is `cratestack_client_store_sqlite::SqliteStateStore`, which implements
`OfflineQueueStore` in new tables created on open; it is the same type that keeps the client's
request journal, and it is separate from the embedded `cratestack-sqlite` backend. Tests:
`crates/cratestack-client-store-sqlite/tests/offline_queue_store.rs` and `offline_queue_flush.rs` (end
to end against `CoseEnvelope::server_windowed` with an `InMemoryReplayWindowStore`).

## The Dart client

*(Since 0.15.4, [cratestack#1151](https://github.com/cratestack/cratestack/issues/1151); through 0.15.3, a Dart or Flutter app cannot seal a request.)*
`package:cratestack_cbor/cose.dart` seals requests and opens responses for a Dart or Flutter app. It is
not a Dart implementation of COSE: ADR 0006 section 11 keeps one, so the call goes over the bridge the
codec already uses to the same `cratestack-cose` the server runs (`flutter_rust_bridge` on native
platforms, the `cratestack-cbor-wasm` build on the web). The canonical query and the AAD are built by
that Rust code, and there is no crypto in the package's `lib/`. An app that only uses the codec imports
nothing new.

```dart
import 'package:cratestack_cbor/cose.dart';

final envelope = await ClientEnvelope.create(
  signer: Ed25519Signer.fromSeed(seed), // in memory: never a device key
  serverKeys: [CoseServerKey.ed25519(serverPublicKey)], // pinned at enrolment
  audience: 'payments', // the server's configured name, never its host
);

final binding = CallBinding(
  method: 'POST',
  route: 'procedure.echo', // the RPC op id, or the REST route template
  contractSha: opContractDigest, // 32 bytes
);
final sealed = await envelope.sealRequest(cborPayload, binding);
// POST `sealed` with Content-Type and Accept: envelope.mediaType, and
// Cratestack-Contract: ClientEnvelope.contractHeaderValue(opContractDigest)
final opened = await envelope.openResponse(
  responseBody,
  binding: binding,
  sealedRequest: sealed,
  status: 200,
);
final reply = codec.decodeJson(opened.payload); // opened.payload is CBOR
```

`ClientEnvelope.create` starts the backend if nothing has yet, and returns an envelope for one
service. `sealRequest` takes the CBOR payload and resolves to the bytes to send. `openResponse` takes
the response body, the exact bytes you sent, and the HTTP status, and resolves to the verified
payload with the signer's `kid`, its algorithm and the key's RFC 9679 thumbprint. `mode`, `mediaType`
and `kid` are getters on the envelope.

**The binding.** A `CallBinding` is what one call's signature is bound to, as in
[What is bound](#what-is-bound). The audience is the envelope's, so it is not repeated per call.

| Field | What to pass |
|---|---|
| `method`, `route` | the HTTP method, and the RPC op id (`procedure.echo`) or the REST route template (`/widgets/{id}`) |
| `pathParams` | the REST path values in template order; empty for RPC |
| `query` | the query string in any spelling; it is canonicalised before it binds |
| `contractSha` | the op's 32-byte contract digest |
| `idempotencyKey`, `ifMatch` | the header values, if the request carries them |

Where the digest comes from: a client generated by `generate-dart` carries `cratestackOpContracts`,
keyed like the Rust client's `OP_CONTRACTS` (the RPC op id, `batch` for `transport rpc`, or
`<METHOD> <route template>` on REST), with the digests as lowercase hex, so decode the hex to 32 bytes.
`cratestack contract digest --schema <file>` prints the same values. The generated Dart code itself
still sends unsigned requests; sealing is a call you make around its transport.

- **Mount parameters come first.** `pathParams` is the list the server's router matched, in order. If
  it is nested under a path with parameters (`nest("/t/{tenant}", ..)`), the mount's values come
  before the route's own, as in the Rust client's `with_mount_params`.
- **Send the bound headers yourself.** An `Idempotency-Key` or `If-Match` goes into the `CallBinding`
  *and* onto the request, byte for byte, or the server answers `401`.
- **Send `Cratestack-Contract`.** `ClientEnvelope.contractHeaderValue(digest)` gives its value (11
  characters of unpadded base64url). It is not bound; it tells a server that accepts several digests
  which one you sealed under. Call it after `create`, because it needs the backend started.
- **Reseal, never replay.** Each seal carries a fresh `cti`, so a retry calls `sealRequest` again.
- **Redirects.** The same rule as the [Rust client](#the-rust-client): do not follow them with your
  HTTP client. On the web the browser follows them for you.

**Signers.** Three ship. The first two hold the key in the process's memory; the third never has it:

| Signer | Message | For |
|---|---|---|
| `HmacSigner(CoseAlg.hmac256x64, secret)` (or `hmac256x256`) | `COSE_Mac0`, with a secret of at least 32 random bytes | service to service credentials |
| `Ed25519Signer.fromSeed(seed)` | `COSE_Sign1`, from a 32-byte seed | tests and service credentials |
| `ExternalSigner.esp256(publicKey:, sign:, timeout:)` | `COSE_Sign1` (ESP256); the key stays in the Android Keystore, the Secure Enclave or WebCrypto | a user's device *(Since 0.19.8, [cratestack#1151](https://github.com/cratestack/cratestack/issues/1151).)* |

`CoseSigner` is sealed and gained this third subtype, so an exhaustive `switch` over it needs an `ExternalSigner()` arm.

**The first two are not for a user's device.** A seed in the app's memory is a key an attacker with the process
can read, and Dart cannot wipe memory, so drop the signer once the envelope is built. For a device key use
`ExternalSigner.esp256`, below. For an HMAC
envelope, pin the server with `CoseServerKey.hmac(alg, secret)`; for Sign1 use
`CoseServerKey.ed25519(publicKey)` or `CoseServerKey.p256Sec1(sec1)`, which verifies ESP256.

#### Keystore keys (`ExternalSigner`)

*(Since 0.19.8, [cratestack#1151](https://github.com/cratestack/cratestack/issues/1151).)* A key that must never enter the process signs through a callback. The envelope is given the key's **public**
half and a function that signs; for each request the function receives the complete to-be-signed bytes and
returns an ECDSA signature over the SHA-256 of exactly those bytes. Everything else is `cratestack-cose`'s:
the CBOR, the binding, DER to raw `r || s`, low-`s`, and a check that the signature verifies under your public
key before anything is sent. The `kid` is derived from the public key (`envelope.kid`). It works on native and on the web.

```dart
final signer = ExternalSigner.esp256(
  publicKey: publicKey, // SEC1 point (65 or 33 bytes), or a SubjectPublicKeyInfo
  timeout: const Duration(seconds: 60), // required, no default
  sign: (tbs) async {
    try {
      return SignOutcome.signature(await keystore.sign(tbs));
    } on PromptDismissed {
      return const SignOutcome.cancelled();
    } catch (e) {
      return SignOutcome.failed('keystore unavailable');
    }
  },
);
final envelope = await ClientEnvelope.create(
  signer: signer,
  serverKeys: [CoseServerKey.ed25519(serverPublicKey)],
  audience: 'payments',
);
```

Sign the bytes as given, never a digest, because the platform hashes for you: Android
`Signature.getInstance("SHA256withECDSA")`, iOS `SecKeyCreateSignature(key,
.ecdsaSignatureMessageX962SHA256, tbs, &error)`, web `crypto.subtle.sign({name: 'ECDSA', hash:
'SHA-256'}, key, tbs)`. DER (Android, iOS) and raw `r || s` (WebCrypto) both work, and a high `s` is
normalised. The public key may be a SEC1 point (65 bytes uncompressed or 33 bytes compressed) or a P-256 SubjectPublicKeyInfo (Android's `publicKey.encoded`). Server keys are not the same: `CoseServerKey.p256Sec1` stays SEC1 only, with no SPKI. Keep a `failed` message fixed and free of secrets, never the exception text, because it is logged.

The callback returns a `SignOutcome` rather than throwing: `SignOutcome.signature(bytes)`, `cancelled()`,
`timedOut()` or `failed(message)`. `timeout` is required, has no default, and must be positive; it bounds each
call but does not cancel the platform prompt (the late answer is discarded).

The TypeScript client (`@cratestack/cbor-web`, `@cratestack/cbor-node`) does not expose the three signer codes yet.

**Required only.** Like the Rust client, a Dart envelope seals every request and opens only a response
to a sealed request. There is no `Optional` client and no fallback to plain.

**Errors.** Everything the Rust side refuses is a `CoseException`, a sealed class, so a `switch` over
the caught exception is exhaustive:

| Exception | When |
|---|---|
| `CoseRejected` | any failed verification: a tampered body, a wrong key, a response to another request, a stale or replayed message. It has no message and is the same for every cause, so the client is no oracle for which check failed |
| `CoseMisuse` | local misuse: a key of the wrong length, an empty audience, a binding of the wrong shape, a public key that is not a P-256 point or SPKI (off the curve, another curve, trailing bytes) at `ClientEnvelope.create`, or a signature from an `ExternalSigner` that is not a valid one by its key. The message says what |
| `CoseSignerCancelled` | the callback returned `SignOutcome.cancelled()`: the person dismissed the keystore's prompt. Empty message *(Since 0.19.8, [cratestack#1151](https://github.com/cratestack/cratestack/issues/1151).)* |
| `CoseSignerTimedOut` | the callback returned `SignOutcome.timedOut()`, or exceeded `ExternalSigner.timeout`. Empty message *(Since 0.19.8, [cratestack#1151](https://github.com/cratestack/cratestack/issues/1151).)* |
| `CoseSignerFailed` | the callback returned `SignOutcome.failed(message)` (the message is yours), or threw (the message names only the exception type) *(Since 0.19.8, [cratestack#1151](https://github.com/cratestack/cratestack/issues/1151).)* |

The in-memory signers never throw the three signer exceptions.

Mistakes that can never be right are not a `CoseException`: a digest that is not 32 bytes, a
non-HMAC algorithm for an HMAC type or a non-positive `ExternalSigner` `timeout` is an `ArgumentError` from the constructor, and
`contractHeaderValue` before the backend has started is a `StateError`. A `CoseRejected` on a
response is not the same as the server's refusal of your request: that arrives as a `401` or `426`
without a seal, which you read from the HTTP status, as in the [Rust client's](#the-rust-client)
table.

**Size.** The vendored binaries are built once, so `cratestack-cose` and its crypto add about 460 KB
to the stripped Linux x86_64 library and about 270 KB to the web `.wasm`, for every app that uses
`cratestack_cbor`, signed or not. In `@cratestack/cbor-web` the signing code is a separate
`/cose` subpath and WASM module (since 0.19.4, see [the TypeScript client](#the-typescript-client));
the main entry stays codec-only.

### Compact keys in a sealed Dart call

*(Since 0.18.0.)* To seal compact keys yourself, name the payload types on the `CallBinding`, send the selector
headers it needs, and pass the response's `Cratestack-Payload-Type` back when you open it:

```dart
const compact = 'application/vnd.cratestack.compact+cbor';
final keys = await createCompactKeys(cratestackKeyTables);

final binding = CallBinding(
  method: 'POST',
  route: 'procedure.echo',
  contractSha: opContractDigest,
  payloadType: compact, // omit until this op has answered compact once
  payloadAccept: const [compact, 'application/cbor'],
);
final payload = keys.toCompact(cborPayload, 'procedure.echo', 'request');
final sealed = await envelope.sealRequest(payload, binding);
// send envelope.selectorHeaders(binding) along with the headers above
final opened = await envelope.openResponse(
  responseBody,
  binding: binding,
  sealedRequest: sealed,
  status: 200,
  responsePayloadType: responseHeaders['cratestack-payload-type'],
);
final named = opened.payloadType == compact
    ? keys.fromCompact(opened.payload, 'procedure.echo', 'response')
    : opened.payload;
```

A type that cannot be sealed (an envelope, a `+cbor-seq` stream, multipart) is `CoseMisuse`, and an
answer sealed under a type the binding did not accept is `CoseRejected`. Without `payloadType` and
`payloadAccept` the call is CBOR and byte-identical to before. The web build of the same sealer takes
`payloadType` / `payloadAccept` on its binding object, has `selectorHeaders(binding)`, and its
`openResponse(body, binding, sealedRequest, status, responsePayloadType?)` resolves with
`payloadType`.

## The TypeScript client

*(Since 0.19.4, [cratestack#1010](https://github.com/cratestack/cratestack/issues/1010); through 0.19.3, a generated TypeScript client cannot seal a request.)*
`createCoseClient` and the sealing helpers come from `@cratestack/cbor/cose`. Like the Dart
sealer it is not a second implementation of COSE: the signature, the hash, the canonical query and
the AAD are `cratestack-cose`, reached through WASM in the browser and the napi addon in Node, and
TypeScript only carries bytes and builds headers. The `/cose` subpaths of `@cratestack/cbor-web`
and `@cratestack/cbor-node` are the two platform backends; `@cratestack/cbor/cose` picks one by the
same `node` / `browser` conditions as the codec. The web build loads a **second** WASM module, and
only when you import `/cose`: the codec bundle is unchanged, and a client that does not sign
downloads nothing new.

```ts
import { createCoseClient, createSealedLink } from "@cratestack/cbor/cose";
import { CratestackRpcRuntime, OP_CONTRACTS } from "./runtime";

const cose = await createCoseClient({
  signer: { type: "ed25519-seed", seed },       // 32 bytes
  // The static trust root: the keys a response may be signed with.
  serverKeys: [{ alg: "ed25519", bytes: serverPublicKey }],
  // The server's configured audience, never its host name.
  audience: "payments",
});

const runtime = new CratestackRpcRuntime(origin, {
  links: [createSealedLink({ cose, contracts: OP_CONTRACTS })],
});
```

### Signers

| `signer.type` | Envelope | Key |
|---|---|---|
| `hmac` (`alg`: `hmac256-64` or `hmac256-256`) | COSE_Mac0 | a session key of at least 32 bytes |
| `ed25519-seed` | COSE_Sign1 | a 32-byte seed, held in memory |
| `p256-scalar` | COSE_Sign1 | a 32-byte scalar, held in memory |
| `external` (`alg`: `ed25519` or `esp256`, plus `publicKey`) | COSE_Sign1 | none: your async `sign` callback |

An **external** signer is for a non-extractable WebCrypto key or a platform keystore. `sign`
receives the raw to-be-signed bytes and resolves to the signature. It must sign exactly those
bytes and **must not hash them first**:

```ts
const cose = await createCoseClient({
  signer: {
    type: "external",
    alg: "esp256",
    publicKey: sec1Point, // the SEC1 P-256 point (Ed25519: the 32-byte key)
    // ECDSA P-256 over SHA-256: WebCrypto hashes for you. Raw r || s or DER both work.
    sign: async (tbs) =>
      new Uint8Array(
        await crypto.subtle.sign({ name: "ECDSA", hash: "SHA-256" }, privateKey, tbs),
      ),
    // Ed25519: crypto.subtle.sign("Ed25519", privateKey, tbs)
  },
  serverKeys,
  audience: "payments",
});
```

Rust, not your callback, owns the rest: it converts DER to raw `r || s`, enforces strict low-S, and
verifies the result under the public key you gave. A signature that does not verify is refused
before anything is sent. A signer that throws or rejects surfaces as `CoseFailure` `misuse` with a
fixed message, never your error text.

### Wiring it to a generated client

| Transport | Wire it with |
|---|---|
| RPC | `createSealedLink({ cose, contracts: OP_CONTRACTS })` in the runtime's `links` array. Seals unary and `/rpc/batch` calls; a sealed batch is CBOR both ways |
| REST | `createSealedFetch({ cose, contracts: OP_CONTRACTS, basePath })` as the runtime's `fetch` option. The route template and path parameters come from matching the URL against the keys of `OP_CONTRACTS`. A `POST` that asks for `application/cbor-seq` is sealed as a chain stream *(unreleased on main (after 0.24.0))* |
| RPC `stream()` *(unreleased on main (after 0.24.0))* | `createSealedStreamLink({ cose, contracts: OP_CONTRACTS })` in the runtime's `streamLinks` array. Seals the call and verifies the chain; see [Signed streams from TypeScript](#signed-streams-from-typescript) |
| RPC subscriptions *(since 0.20.4)* | `createSealedSubscriptions({ cose, contracts: OP_CONTRACTS })` as the runtime's `subscriptions.seal`, for subscriptions marked `@frames(unsigned)`; see [From the TypeScript client](#from-the-typescript-client). REST is a `misuse` |

```ts
const runtime = new CratestackRuntime(origin, {
  fetch: createSealedFetch({ cose, contracts: OP_CONTRACTS, basePath: "/api" }),
});
```

Seal at this layer, not in generated code: nothing in a regenerated client changes for it.

#### Fail open by default, fail closed with `requireSealed`

By default the link **fails open**: a call whose op has no entry in `OP_CONTRACTS`, or that `cose`
declines by returning `undefined`, goes out **unsealed**. That is right for a client that mixes
signed and anonymous calls, but a client that must sign every call can ship an unsigned request
without noticing (a stale `OP_CONTRACTS`, a `cose` function that returns `undefined` for the wrong
route).

*(since 0.20.0, [cratestack#1371](https://github.com/cratestack/cratestack/issues/1371))*. Pass `requireSealed: true` to `createSealedLink` (unary and `/rpc/batch`) or
`createSealedFetch` (REST) and such a call is refused **locally, before any `fetch`**, by rejecting
with `SealRequired`. The default (`false` or absent) is unchanged.

```ts
import { CoseFailure, SealRequired, createSealedLink } from "@cratestack/cbor/cose";

const runtime = new CratestackRpcRuntime(origin, {
  links: [createSealedLink({ cose, contracts: OP_CONTRACTS, requireSealed: true })],
});

try {
  await client.getWidget({ id });  // any generated call
} catch (err) {
  if (err instanceof SealRequired) {
    // err.route: the op id, "batch", a REST template key, or "<METHOD> <path>"
    // when no REST template matched. Nothing was sent.
    console.error("refusing to send unsealed:", err.route);
  } else if (err instanceof CoseFailure) {
    // any other seal or verification failure
  } else {
    throw err;
  }
}
```

`SealRequired` is exported from `@cratestack/cbor/cose` (and the `/cose` subpaths of
`@cratestack/cbor-node` and `@cratestack/cbor-web`). It is a subclass of `CoseFailure` with `code`
`misuse` (a wiring problem on this side, not a rejected answer), `name` `"SealRequired"`, and a
`route` field. Check `instanceof SealRequired` to single it out; `instanceof CoseFailure` also
matches it, so existing handlers for `CoseFailure` already catch it. Note that with
`requireSealed: true`, a `cose` function that returns `undefined` for anonymous calls now makes
those calls fail: leave the option off, or use a separate client, for anonymous traffic.

**Mode per call.** `cose` may be a function `({ route, method }) => CoseClient | undefined`, so one
client can use Sign1 before a session exists, Mac0 under the session key after it, and `undefined`
for anonymous calls (sent exactly as they would go without the link). Replacing the session key
means building a new `CoseClient`; there is no shared mutable key state.

### What is bound and what the client sets

The seal binds the method, route template and path parameters, the op's contract digest, the
canonical query (computed by Rust), `Idempotency-Key`, `If-Match`, and the payload type and accept
list. The client reads `Content-Type`, `Accept`, `Idempotency-Key` and `If-Match` from the request it
is about to send, so a compact-keys body is sealed as compact. It sets `Content-Type` and `Accept`
to the envelope media type, plus `Cratestack-Payload-Type`, `Cratestack-Payload-Accept` (when not
plain CBOR) and `Cratestack-Contract`.

### Responses

Like the Rust and Dart clients, a sealed client is a `Required` client:

| The response | The call |
|---|---|
| Sealed, and bound to the digest of the request you sent | opened; the payload becomes the response body, with the `Content-Type` it was sealed under, so the rest of the client behaves as if unsealed |
| Sealed but tampered, for another request (a **replayed** response), another audience or signer, or under a type you did not accept | throws `CoseFailure` `rejected` (empty message, by design) |
| Unsigned success (`2xx`) | refused: throws `CoseFailure` `rejected`. An unsigned success is never believed |
| Unsigned non-ok response (a gateway's `401`, the layer's `415` or `426`) | passed through unchanged. A hint, never proof |

`CoseFailure.code` is `rejected` for every failed verification, or `misuse` for a bad key, a
binding of the wrong shape, a failing signer or, with `requireSealed`, a call that could not be
sealed (`SealRequired`). `serverKeys` is the static trust root, the same as
the Rust client. A response is bound to the request it answers, but **there is no response-expiry
check**, as in Rust: a response is not refused for its age.


### Signed streams from TypeScript

*(Unreleased on main (after 0.24.0), [cratestack#1559](https://github.com/cratestack/cratestack/pull/1559), refs [#1010](https://github.com/cratestack/cratestack/issues/1010), ADR 0006 sections 6, 8 and 11.)*
The TypeScript client verifies [chain mode](#signed-streams-chain-mode) with a Sign1 client. The verifier is
`ChainVerifier` through WASM or the napi addon, so there is no hash or signature logic in TypeScript. Framing
stays TypeScript's: the cbor-seq boundary scanner, as the ADR says.

**The easy way: a link or `fetch`.**

```ts
import { createCoseClient, createSealedStreamLink } from "@cratestack/cbor/cose";

const runtime = new CratestackRpcRuntime(origin, {
  links: [createSealedLink({ cose, contracts: OP_CONTRACTS })],
  streamLinks: [createSealedStreamLink({ cose, contracts: OP_CONTRACTS })],
});
for await (const tick of runtime.stream<Tick>("procedure.ticks", { count: 100 })) { /* verified */ }
```

- **`createSealedStreamLink({ cose, contracts, requireSealed? })`** is an `RpcStreamLink`. It seals a generated RPC
  client's `stream()` under the op id, asks for `application/vnd.cratestack.cose-seq+cbor-seq`, and hands the
  reader the plain `application/cbor-seq` stream the unsigned path would have produced. `requireSealed` and an op
  with no contract behave as for `createSealedLink`.
- **`createSealedFetch` (REST) and `sealedFetch`** do the same for a `POST` whose `Accept` asks for
  `application/cbor-seq`. **Behaviour change:** `createSealedFetch` used to throw `CoseFailure` `misuse` for any
  call that asked for `application/cbor-seq`; it now seals it as a chain stream. A `text/event-stream` call still
  throws `misuse`, and a `GET` still cannot be sealed ([#1407](https://github.com/cratestack/cratestack/issues/1407)).
- **Sign1 only.** A Mac0 client throws `misuse` before anything is sent (a Mac0 holder could forge a chain).
- **Resuming** *(unreleased on main (after 0.24.0))*: all three take `resume: { tracker?, from? }` to continue a dropped
  `@stream(resumable)`, see [Resuming from the TypeScript client](#resuming-from-the-typescript-client).

**What the reader gets.**

- **Items are released only after a covering checkpoint verified.** This is the Rust client's `Verified`
  consumption; TypeScript has no `Optimistic` mode. An item is at most one checkpoint interval late (64 items,
  32 KiB or 2 s by server default).
- **A failed producer** ends the stream with the `Tag(48900)` sentinel, carrying the error body the terminal
  checkpoint signed, after the items it covers.
- **A cap.** A stream that holds more than 16 MiB of items that no checkpoint covers is refused, as the Rust
  client does.
- **A stream that does not verify errors the body with `CoseFailure` `rejected`** (at the `fetch` boundary, with no detail): a tampered,
  dropped, reordered, injected or spliced item, a checkpoint of another response, status or key, data after the
  terminal checkpoint, and an unsigned `Tag(48900)` item. The items since the last checkpoint are never
  delivered. A body that is cut short, inside an item or before the terminal checkpoint, rejects the same way and
  never ends as a success.
- **An unsigned stream answer is never believed.** An answer that is `ok` but is not the signed stream (a proxy
  stripped the signing) rejects, and a repeated `Content-Type` is not the stream asked for.

**The pieces, for a transport of your own.** `client.openStream(binding, sealedRequest, status,
responsePayloadType)` returns a `CoseStreamOpener`; `CoseChunkFeeder` (from `@cratestack/cbor/cose`, defined in
`@cratestack/ts-types`) wraps one and takes the chunks a `fetch` body hands over.

```ts
const feeder = new CoseChunkFeeder(cose.openStream(binding, sealed, response.status, payloadType));
for await (const chunk of body) {
  for (const { item, event } of feeder.feed(chunk)) {
    // event.kind: "item" (hashed, not yet authentic), "covers" (the first `covered` items are authentic),
    // or "end" (terminal checkpoint verified; `failed` is the signed error body of a producer that failed).
  }
}
feeder.finish(); // throws CoseFailure `rejected` unless the terminal checkpoint verified
```

`CoseStreamOpener.frame(item)` and `finish()` throw `CoseFailure` `rejected` for every refusal, and the opener
takes nothing after the first. **You** must hold items back until a `covers` or `end` event; the opener does not
buffer them.

Tests: `packages/cratestack-cbor/tests/sealed-chain.test.ts`, and the shared vectors
`crates/cratestack-cose/tests/vectors/chain.json` (two signed streams and fourteen refusals) and `keyset.json`,
which the Rust, napi, WASM and both TypeScript conformance suites check. The `cose` WASM artifact of
`@cratestack/cbor-web` grows by about 64 KB raw and 13.5 KB gzipped; the codec artifact is unchanged.

### Limits

- **`stream()` is sealed only through `createSealedStreamLink`.** *(Unreleased on main (after 0.24.0).)* A
  plain `stream()` bypasses the `links` chain, as `rpc-transport` says, and is not sealed; add the stream link and it
  is, in chain mode ([Signed streams from TypeScript](#signed-streams-from-typescript)). Through 0.24.0 no
  TypeScript call was a sealed stream. A subscription marked `@frames(unsigned)` is opened signed through
  `createSealedSubscriptions`, with plain frames. Through 0.24.0 an **unmarked**
  subscription was refused by the TypeScript client; *(unreleased on main (after 0.24.0))* it is read as a verified chain over RPC
  ([Signed subscriptions in chain mode](#signed-subscriptions-in-chain-mode)), and a REST route is still refused.
- **No trust-chain verification** (founder list, intermediates, the replica certificate in a
  reply): `serverKeys` is the whole trust root. This waits on the Rust side too.
- **`prepare` / `executePrepared` and sealing links.** RPC custom unary links, a sealing link
  included, are rejected by prepared requests (see
  [Prepared requests](./typescript-client-generation#prepared-requests)).
- **A `415` falls back to named bodies.** *(Since 0.19.4.)* A `415` to a compact request takes that
  op back to named bodies from the next call. The refused call is not retried. See
  [Compact field keys](./payload-size#compact-field-keys).

## Claim objects

*(Since 0.17.0, [cratestack#1231](https://github.com/cratestack/cratestack/issues/1231).)*
A claim object is a signed payload that does **not** die with a request. It is a separate format in
`cratestack-cose`, built for a payload that one device signs offline and another device delivers
later: a QR code scanned by a terminal that is online, a voucher handed over by a messaging app. The
envelope above cannot carry that. It is bound to one request, and the layer refuses it outside a
±300 s `iat` window (`DEFAULT_SKEW_SECS`) or on a repeated `cti`. Whether a claim object has
expired, or may be presented twice, is the **application's** decision, so the crate does not make it.

| | Transport envelope | Claim object |
|---|---|---|
| Bound to | one request (service, route, query, op contract) | nothing but its own `typ` and the `external_aad` you choose |
| Freshness | `iat` within ±300 s, enforced by the layer | none; `exp` is yours to check |
| Replay | refused by the nonce store | none; `cti` is yours to record |
| Opened by | `EnvelopeLayer` / `ClientEnvelope` | `open_claims`, called from your own code |
| Algorithms | Ed25519, ESP256, HMAC (`COSE_Mac0`) | Ed25519 and ESP256 only |

Use the envelope for a call between a client and a service. Use a claim object when the payload
itself must travel on its own and be verified by whoever receives it. A claim object is not a
replacement for the envelope on a request: it carries no binding to one and does no replay
protection.

### Sign and open

```rust
use cratestack::cose::{CwtClaims, Ed25519Signer, StaticVerifierResolver, open_claims, sign_claims};

const TYP: &str = "application/vnd.example.grant+cwt";

// Offline, on the issuing device.
let signer = Ed25519Signer::from_seed(&seed);
let claims = CwtClaims {
    aud: Some("terminal-fleet".into()),
    exp: Some(now + 3_600),
    iat: Some(now),
    cti: Some(grant_id.to_vec()), // unique, if you want it single-use
};
let bytes = sign_claims(&signer, TYP, &claims, &payload, b"tenant-1").await?;

// Later, on whichever device or service receives the bytes.
let resolver = StaticVerifierResolver::new().with_key(signer.verify_key());
let opened = open_claims(&resolver, &bytes, TYP, b"tenant-1").await?;

// open_claims has verified the signature and nothing else. Now decide.
if opened.claims.exp.is_none_or(|exp| exp < now) { /* expired, or never meant to be accepted */ }
if opened.claims.aud.as_deref() != Some("terminal-fleet") { /* not for us */ }
if !seen_ids.insert(opened.claims.cti.clone()) { /* already accepted once */ }
let grant = opened.payload; // exactly the bytes that were signed
```

`sign_claims(signer, typ, &CwtClaims, payload, external_aad)` returns the object's bytes.
`open_claims(resolver, bytes, expected_typ, external_aad)` returns an `OpenedClaims`: the `kid`, the
`alg`, the `key_thumbprint` of the key that verified (two keys can share a `kid`, so the thumbprint
identifies the signer), the `claims` and the `payload`. The signer and the resolver are the
envelope's own `CoseSigner` and `CoseVerifierResolver`, so an in-process key, a KMS or an HSM all
work, and `StaticVerifierResolver` and `RegistryVerifierResolver` resolve keys as before.

### What the crate checks, and what it leaves to you

`open_claims` verifies the signature and the `typ`. It does **not** read a clock and it does **not**
remember anything. In particular:

- **An object with no `exp` never expires.** The same bytes open as many times as they are
  presented. Put an `exp` in every object that should not live forever, and compare it with your
  own clock.
- **`aud` is not compared.** Check it against the audience you serve.
- **`cti` is not recorded.** To make an object single-use, give it a `cti` and keep the ones you
  accepted, in a store whose lifetime matches the object's.
- **Verified is not fresh.** The `OpenedClaims` doc says so on purpose: a valid signature means
  the holder of the key signed these bytes at some point, nothing more.

### The wire shape

A tagged `COSE_Sign1` (tag 18), RFC 9052:

```text
18([
  protected   : bstr .cbor { 1: alg, 4: kid, ? 15: { ? 3: aud, ? 4: exp, ? 6: iat, ? 7: cti }, 16: typ },
  unprotected : {},
  payload     : bstr,         ; embedded, never detached
  signature   : bstr
])
```

- `alg` is Ed25519 (`-19`) or ESP256 (`-9`), the fully specified ids of RFC 9864; `kid` is the 8-byte thumbprint prefix, as in the envelope.
- Label `15` carries the CWT claims (RFC 8392, in a COSE header by RFC 9597). Each claim is written
  only when present. `aud` is a single string of at most `MAX_AUD_LEN` (256) bytes, `exp` and `iat`
  are whole seconds since the Unix epoch, and `cti` is 1 to `MAX_CTI_LEN` (64) bytes.
- Label `16` is `typ` (RFC 9596), **mandatory**, 1 to `MAX_TYP_LEN` (128) bytes. It names what the
  object is, it is signed, and `open_claims` refuses any other (`WrongType`), so an object minted
  for one purpose cannot be presented as another.
- `external_aad` is signed but not sent: the opener must supply the same bytes. Put in it what the
  object is bound to without carrying, such as a tenant or a purpose. Empty is fine.
- Encoding is deterministic (RFC 8949 section 4.2.1) and an ESP256 signature is low-`s`. The opener is
  as strict as the envelope's: no unknown, duplicate or out-of-order label, no non-minimal or
  indefinite head, nothing unprotected, no detached payload, no trailing bytes.

### Kept apart from the envelope

The envelope's parser refuses header label `16` and the claim opener requires it. So a claim object
presented to the `EnvelopeLayer` is refused, and an envelope presented to `open_claims` is
`Malformed`, even when both were correctly signed. `cratestack-cose`'s
`tests/claims_domain_separation.rs` checks both directions.

### Errors

`open_claims` and `sign_claims` return `ClaimsError` (`#[non_exhaustive]`, so match with a
wildcard arm):

| Variant | Meaning |
|---|---|
| `Malformed` | Not a canonical, tagged claim object: a wrong tag or encoding, an unknown or out-of-order label, a non-empty unprotected header, a detached payload, a missing `typ` (a transport envelope looks like this), a MAC algorithm, trailing bytes. |
| `WrongType` | Well formed, but its `typ` is not the one expected. |
| `Unverified` | No key the resolver returned verified it. An unknown `kid`, a bad signature and a different `external_aad` are the same answer on purpose. |
| `Resolver` | The key resolver failed: an outage, not a verdict on the object. |
| `Signer` | The signer failed: an outage, not a verdict on the inputs. |
| `Misuse` | Your inputs or signer are wrong: an HMAC signer, a `kid` that is not 8 bytes, an empty or oversized `typ`, `aud` or `cti`, a signature of the wrong length. |

The verdict variants carry nothing about the bytes received, so forwarding one to the peer leaks
nothing beyond the variant. `ClaimsError::into_error()` maps `Malformed`, `WrongType` and
`Unverified` to the envelope's coarse `401`, and everything else to a `500`.

## Evolving a schema under signed clients

A signed request binds the digest of **the op it calls** (binding version 2). That digest covers the
op's transport, key and kind, its input and output types, and every model, type and enum reachable
from them, in their wire projection. It does not cover anything that only the server runs or
stores. So, for a client built from an older schema:

| You change | The client's calls |
| --- | --- |
| A policy (`@@allow`, `@allow`, `@authorize`), an `@@index`, `@@sql`, `@@audit`, a validator (`@length`, `@regex`, ...), `@no_rate_limit`, `@no_idempotency`, `@isolation`, the `auth` block, the datasource | keep working: no op's digest moves |
| Add a procedure, a model, a type | keep working: no existing op's digest moves (but a signed `/rpc/batch` is refused, see the footnote) |
| Add, remove or retype a field of a model or type, change an argument or return type, an enum's variants, `@@paged`, the transport | the ops that reach it get the `426`; every other op keeps working |
| A field marked `@server_only` | keeps working: it is on no wire |

A signed `/rpc/batch` binds the whole-contract digest for now, so **any row above that changes the client contract, including "add a procedure", refuses a signed batch** from an older client with the `426` (see [Limits](#limits)).

A `.cstack` edit that changes an op's shape is therefore a deliberate, per-op break, and the cheapest
way to make one is to add a new procedure beside the old one. The reviewed list of attributes that do
not count (`DROPPED_ATTRIBUTES`) is fail-loud: an attribute the list does not name counts, so a newly
added attribute moves digests until it is reviewed onto the list. `cratestack contract digest` prints
every op's digest and `cratestack contract print --op <key>` the canonical form that is hashed, which
is how to see why one moved.

### How the server picks the digest

The AAD is never sent, and a server can accept more than one digest for an op, so the client names
the one it used in a header that is **not bound and not trusted**:

```text
Cratestack-Contract: <first 8 bytes of the op digest, unpadded base64url>   (11 characters)
```

```mermaid
sequenceDiagram
    participant C as Client (built from the old schema)
    participant L as EnvelopeLayer (server, new schema)
    participant H as Handler
    C->>L: POST /rpc/procedure.ping, Cratestack-Contract: sel(ping@old), body sealed under ping@old
    Note over L: ping@new = ping@old (unchanged by a policy and validator edit), so the selector names an accepted digest
    L->>L: open under ping@old (one verification)
    L->>H: plain payload
    H-->>L: response
    L-->>C: 200, sealed under ping@old (the digest the request used)
    C->>L: POST /rpc/procedure.retyped, Cratestack-Contract: sel(retyped@old)
    Note over L: retyped's accepted list is [retyped@new]: no match
    L-->>C: 426 contract_unsupported (unsigned, before any key lookup)
    Note over C: EnvelopeError::ContractUnsupported { op }
```

- **The header selects, it never widens.** It only chooses among digests the server already accepts
  for the op, and the signature covers all 32 bytes, so a lie is the ordinary `401`.
- **A selector that names no accepted digest is an unsigned `426`** with `RpcErrorBody { code:
  "contract_unsupported" }` (REST `CONTRACT_UNSUPPORTED`), answered before any key lookup. It
  reveals only that this op's shape is no longer served, which every client binary already carries;
  it is unsigned, so the client treats it as a hint. The same answer goes to an unsigned,
  nonce-bound request whose well-formed selector names nothing, so both paths behave alike.
- **Why the `426` carries no `Upgrade` header.** RFC 9110 §15.5.22 asks for one. `Upgrade` is a
  connection-level field (§7.8), forbidden on HTTP/2 (RFC 9113 §8.2.2), stripped by hyper's h2
  server and dropped by proxies, and no protocol token names "this op's contract", so a compliant
  header could neither arrive nor say anything. Every other status already means something here
  (`409` is the idempotency and transaction layers, `410` is heuristically cacheable, `412` belongs
  to conditional headers, `400` is the malformed selector), so `426` is kept and the client
  recognises the refusal by the body's code alone, never by the status: a proxy's own `426` stays
  `Unsigned`.
- **Without the header** (a hand-built client) the layer tries the op's accepted digests newest first,
  at most `max_contract_trials` (default 4). A message's nonce is recorded only once it verifies, so a
  failed trial burns nothing. The COSE envelope parses the message and resolves its key **once**
  (`open_request_any`) and repeats only the signature check, so a forged message costs one parse, one
  key resolution and at most that many verifications.
- **The response is sealed under the digest the request used**, and the client opens it under the
  digest it sent.
- **A digest from another op is refused**: op B's accepted list does not hold op A's digest, even with
  a matching route and selector.

The accepted list per op is `[current]` until the server names a contract lock (next section), which
only appends older digests to it.

### Keeping older clients working through a compatible change

Adding an optional field to a model or an args type changes the digest of every op that reaches it,
yet an old client's messages still decode under the new shape. To keep accepting them, commit a
**contract lock** next to the schema and name it in the server macro:

```rust
cratestack::include_server_schema!(
    "schemas/app.cstack",
    db = Postgres,
    contracts = "schemas/app.contracts.lock"
);
```

```bash
# before shipping a client build: record the current contracts as a generation
cratestack contract lock  --schema schemas/app.cstack --lock schemas/app.contracts.lock --note "store 1.4.7"
# in CI: fail when the current contract is unlocked, or breaks a locked one
cratestack contract check --schema schemas/app.cstack --lock schemas/app.contracts.lock
# later: stop accepting old generations, or one op's older clients
cratestack contract prune --lock schemas/app.contracts.lock --keep 5
cratestack contract prune --lock schemas/app.contracts.lock --op procedure.placeOrder
```

**Exit codes** for `contract lock|check|prune`: `0` ok, `1` a failed verdict (`check`: the current
contract is not locked, or breaks a locked one; `lock`: it breaks a locked one), `2` a tool error (an
unreadable schema or lock, a bad date or flag value). `check --json` prints one JSON document on every
path, so a CI parser never meets an empty stdout; a tool error is `{"ok": false, "error": "...",
"client_contract": ..., "locked": false, "incompatible": []}` with exit `2`.

The lock is JSON: `contracts` holds each distinct canonical op contract once, under its digest, and
`generations` (oldest first) records, per locked moment, the client contract digest, a `locked_at`
date, a `note` and each op's digest at that moment. The macro recomputes every stored contract's
digest (a hand edit is a compile error), reads the file at expansion with `fs::read_to_string`
(an `include_bytes!` of it only makes cargo track it, so editing it rebuilds the crate), and emits `ACCEPTED_CONTRACTS` as `[current, ...locked, newest first]` per op. No clock is
read at build time: dates come from `contract lock --date` (default today, UTC). A date is a real
`YYYY-MM-DD` calendar date, checked where it enters (`--date`, a lock file's `locked_at`) and
compared as a date by `prune --before`; `10/02/2026` is refused rather than compared as text, which
would have pruned a generation locked yesterday. A lock of a format this build does not know is
reported as "format N".

```mermaid
stateDiagram-v2
    [*] --> Shipped: contract lock (a generation is recorded)
    Shipped --> Accepted: the schema changes compatibly
    Accepted --> Accepted: more compatible changes, more generations
    Accepted --> Refused: a breaking change to an op (compile error until pruned)
    Refused --> Accepted: contract prune --op, then the op's older clients get the 426
    Accepted --> [*]: contract prune --keep, --before, --generation
```

**What counts as compatible.** Every locked contract of an op the schema still has is judged against
the current one by a conservative classifier (anything it does not recognise is breaking), at compile
time and by `contract check`. Old is the signer's shape:

- The op's transport, key, kind, verb, model, procedure name, return type and kept attributes are
  unchanged.
- An argument or field may be **added** only as optional. The one exception is a field with
  `@default` **on a model op's own model**: only a model's create input leaves a `@default` field
  out. A `type`, or a model reached as a procedure argument, decodes a `@default` field as required,
  so an old client's message would fail to decode; that is refused. A `FindMany<T>?` argument is
  refused too (its generated field is never optional and has no default); `Page<T>` cannot be an
  argument at all. A required argument, or a field only the input reaches, may **become optional**. Variants may be
  **appended** to an enum only the input reaches. A declaration only the output reaches may gain any
  field, because decoders ignore keys they do not know.
- Everything else is breaking, notably: removing an argument or field (the signed value would be
  silently ignored, a meaning the signer never produced), any retype, an arity change in a direction
  that reads it, a variant added to an enum an old client decodes, inserting, removing or reordering
  variants, reordering arguments, and adding, removing or changing an attribute of a kept field or
  declaration (a `@default` field is not in the create input, so adding one to an existing field
  drops what an old client sent). A model op's model counts as both input and output.

An incompatible locked entry is a **compile error** naming the op and the reason. Shipping the break
on purpose is `cratestack contract prune --op <key>`: older clients of that op get the `426` and no
other op is touched. `contract lock` refuses to write while the current contract breaks a locked one,
so the prune is always a separate, reviewed step. Each compatible rule is backed by a fixture-based
round trip through the generated types (not random inputs), and the refused `@default` case is
pinned the same way. A signed `/rpc/batch` never takes history (see
[Limits](#limits)). A lock holds every distinct contract of every generation, so its first generation
is the size of the whole client contract; later ones add only the ops that changed.

### Upgrading from binding version 1

Binding version 2 is a flag day. A 0.15.2-or-later server refuses a 0.15.0 or 0.15.1 client's messages
and a 0.15.2-or-later client's are refused by a 0.15.0 or 0.15.1 server, both as the coarse unsigned `401`. Nothing in the AAD's layout moved
except what element 7 holds, so the version number is what tells the two apart, and there is no opt-in
to keep accepting version 1. A custom `BindingResolver` (a versioned `/v1/...` route, say) must map
its routes to op keys: return the op id as the route, or call `ResolvedRoute::with_contract_key`;
a signed request to a route with no contract row is a logged `500`. The shared vectors in
`cratestack-cose/tests/vectors` are regenerated for version 2, with `neg-binding-v1`,
`neg-contract-sha` and `neg-contract-cross-op`.

## Migrating from `HmacEnvelope`

`cratestack_core::HmacEnvelope` and `SealedEnvelope` (the HS256 envelope) were **deprecated in 0.19.6**
([cratestack#1018](https://github.com/cratestack/cratestack/issues/1018)) and are **removed**
*(removed in 0.20.0, [cratestack#1357](https://github.com/cratestack/cratestack/issues/1357))*.
Code that still names either type no longer compiles. They are replaced by
COSE_Mac0 mode of the envelope on this page ([ADR 0006](/internals/cose-envelope-adr)). The old type MACs a JSON
re-serialization of the body while the wire carries CBOR, and costs 147 B per message; Mac0 MACs the payload bytes
that travel and costs 41 B.

`KeyProvider`, `NonceStore`, `InMemoryNonceStore` and `StaticKeyProvider` stay in `cratestack_core`, at the same
paths; the COSE envelope builds on them. `cratestack-core` no longer depends on `hmac` or `subtle`.

| `HmacEnvelope` | COSE_Mac0 |
| --- | --- |
| `HmacEnvelope::new(keys, kid)` | `CoseEnvelope::server(CoseMode::Mac0, signer, resolver, nonce_store)` or `CoseEnvelope::client(..)` |
| `KeyProvider` secrets, looked up by string `kid` | `KeyProviderMacKeys::load(&provider, alg, key_ids).await?`, which resolves the secrets once and gives you the signer (`signer(id)`) and the verifier resolver |
| `NonceStore` | The same `NonceStore` passes straight through; the Mac0 `cti` is the nonce |
| `seal(json)` / `open(&SealedEnvelope)` by hand | The `envelope_layer(..)` on the server and `CratestackClient::with_envelope(..)` on the client seal and open for you |
| `with_clock_skew_secs` | The same 300 s default skew applies |

What changes for you:

- **Secrets must be random and at least 32 bytes.** `HmacEnvelope` accepted any length; Mac0 refuses a shorter
  secret, and its `kid` publishes 64 bits of the secret's thumbprint, so a guessable secret can be found offline.
- **The wire changes.** A Mac0 message is a COSE_Mac0 CBOR structure bound to the request's audience, method,
  route and contract, not a `{ kid, alg, ts, nonce, body, mac }` map. Client and server move together; there is no
  mode in which one accepts the other's messages.
- **Streams are not sealed** until ADR 0006 P1, as for every COSE mode (see [Limits](#limits)).

## Signed subscriptions (`@frames(unsigned)`)

*Since 0.20.4, [cratestack#1378](https://github.com/cratestack/cratestack/issues/1378): the server (part B1) and the generated Rust, TypeScript and Dart clients (part B2).*

A stream cannot be sealed until `chain` mode, so a signed client could not subscribe at all: a signed open of a subscription was a sealed `406`. A subscription procedure may now opt in:

```text
subscription procedure roomMessages(args: RoomArgs): RoomEvent
  @frames(unsigned)
  @allow(auth() != null)
```

Then the **open** is signed and verified exactly like a unary call (signature, `kid`, audience, replay, nonce, op contract), `@allow` runs against the principal that signature names, and the **frames that answer are plain**. Everything else stays a sealed `406`, and a layer built by hand with no `SUBSCRIPTION_FRAMES` table opens nothing.

::: warning The frames are hints, not evidence
Nothing signs the frames, the `Cratestack-Frames` header or the request's `Accept`. A relay inside TLS termination can forge, drop or end them. Use `@frames(unsigned)` only when a frame carries an id and the client re-reads through a sealed call. `@@subscribe` model feeds carry rows, so they are not eligible. The threat model is in [ADR 0006](../internals/cose-envelope-adr#amendment-signed-subscription-open-with-unsigned-frames).
:::

### Opening one

| | RPC | REST |
|---|---|---|
| Method and path | `POST /rpc/subscribe/{op_id}` (sealed message is the body), or `GET` with the input as a query | `GET /$procs/<name>`, sealed message as the body |
| Browsers | can send the `POST` | cannot: a `GET` with a body is not sendable from `fetch` or wasm ([cratestack#1407](https://github.com/cratestack/cratestack/issues/1407)) |
| `HEAD` | sealed `406` | sealed `406` |

The request's single `Accept` must contain, literally, `application/cbor-seq` or `text/event-stream`. The first one listed wins; `*/*`, no `Accept`, or two `Accept` headers is a sealed `406`. The `406` means two things now: the subscription is not marked, or the open names no stream.

A `2xx` stream comes back unsealed with `Cratestack-Frames: unsigned` and `Cache-Control: no-store`. Every other answer is sealed, so a `403` from `@allow` is a sealed error, never taken for frames. This holds in every mode that accepts a signed request (`Required`, `Optional` and `UnsignedRequestSealedReply`): it is the one exception to "a signed request is always answered sealed". A tampered, replayed or wrongly addressed open is still the coarse unsigned `401`, and an old op contract the unsigned `426`.

An unsigned `POST` to a subscribe route under `policy(EnvelopeMode::Required)` was already refused (a `405`) and is now the coarse unsigned `401`. It reached the handler unsigned under any policy whose `unresolved_mode` is not strict (for example `policy(EnvelopeMode::Required).unresolved_mode(Optional)`, or a custom `EnvelopePolicy`), because the resolver did not bind `POST` there: a pre-existing bypass this closes. Under `policy(EnvelopeMode::UnsignedRequestSealedReply)`, an unsigned `POST` to a subscribe route changes from a `405` to the unsigned sealed-reply path, which refuses a subscription with the unsigned `406` before the handler runs.

### From the generated clients

All three open a marked subscription signed *(since 0.20.4)*. A client that holds an envelope never sends a subscription in plain: it seals the open or refuses it locally, with nothing sent.

#### From the Rust client

`subscribe()` on a client with an envelope opens a target the schema marks `@frames(unsigned)` by sealing the request: on RPC a `POST /rpc/subscribe/{op_id}` with the input as its CBOR body, on REST a `GET` with the canonical query and the sealed message as the body. `Accept` is the stream type and `application/cose`: the stream if the server accepts the open, a sealed refusal if it does not. Every `subscribe()` seals anew with a fresh nonce, so a resubscribe is never a replay.

```rust
let runtime = CratestackClient::cbor(config).with_envelope(envelope)?;
let client = cratestack_schema::client::Client::new(runtime);
let mut feed = client.procedures().room_messages(&args).await?; // a ClientSubscription
while let Some(item) = feed.recv().await {
    let id = item?; // a hint: re-read the record through a sealed call
}
```

`SubscriptionTransport::Auto` picks `application/cbor-seq` (a client with an envelope never falls back to a socket); `Sse` and `CborSeq` are honoured. What it refuses, as `EnvelopeError::StreamsUnsupported` before anything is sent:

- a subscription the schema does not mark (a model feed is never marked);
- a `WebSocket` or `WebTransport` pin;
- a REST route on `wasm32`, because a `GET` with a body is not sendable from `fetch` (use `transport rpc`);
- a `@stream` procedure and the `*_streamed` calls, **through 0.24.0**. *(Unreleased on main (after 0.24.0).)* These are no longer a subscription refusal: a Sign1 client reads them as a verified chain ([Reading a signed stream](#reading-a-signed-stream-from-the-rust-client)), and only a Mac0 envelope or a non-CBOR codec still gets `StreamsUnsupported`.

The answer is checked, because the frames are hints. A response that is not a COSE message is the stream only if it is a `2xx` with `Cratestack-Frames` exactly once, valued `unsigned`, and a `Content-Type` that is the stream type asked for. Anything else is `EnvelopeError::UnsignedFramesRefused` (code `envelope_unsigned_frames_refused`): a plain `200` a proxy forged, or a stream whose marker a proxy stripped, is never read as frames. A sealed answer is opened: a refusal is the usual `Remote` error (a `403` from `@allow`, say), a sealed `2xx` is `InvalidResponse`. An unsigned non-`2xx` is `ContractUnsupported` for the `426` contract refusal and `Unsigned { status }` otherwise. When the server cuts the stream at `max_signed_stream_life` the receiver yields `Remote` with status `503` and the message `stream lifetime`: resubscribe with a jittered backoff.

#### From the TypeScript client

`createSealedSubscriptions({ cose, contracts })` from `@cratestack/cbor/cose` builds the sealer the generated runtime takes as `subscriptions.seal`:

```ts
import { createCoseClient, createSealedSubscriptions } from "@cratestack/cbor/cose";
import { CratestackRpcRuntime, OP_CONTRACTS } from "./runtime";

const runtime = new CratestackRpcRuntime(origin, {
  links: [createSealedLink({ cose, contracts: OP_CONTRACTS })],
  subscriptions: { seal: createSealedSubscriptions({ cose, contracts: OP_CONTRACTS }) },
});
for await (const message of client.procedures.roomMessages({ args: { roomId } })) {
  // a hint: re-read through a sealed call
}
```

It is **RPC only**: the open is a `POST` of the input's CBOR, and a REST route throws `CoseFailure` with code `misuse` before any `fetch`, because `fetch` refuses a body on a `GET` ([cratestack#1407](https://github.com/cratestack/cratestack/issues/1407)). It never opens in plain: an op with no contract in `OP_CONTRACTS`, or one `cose` declines, throws `SealRequired`. With a sealer set, `transport: "auto"` picks `"cbor-seq"`, `"sse"` is honoured for a marked subscription, and a socket pin (`"websocket"`, `"webtransport"`) throws a `CratestackSubscriptionError` with code `streams_unsupported`, with nothing sent. An **unmarked** subscription throws it too through 0.24.0; *unreleased on main (after 0.24.0)* the sealer opens it as a [verified chain](#signed-subscriptions-in-chain-mode) on `"auto"` and `"cbor-seq"`, and only an `"sse"` pin or a sealer without `chainFetchFor` is still `streams_unsupported`. The sealer checks the answer as the Rust client does: a missing or repeated marker, a marker other than `unsigned`, or another `Content-Type` than the stream type asked for throws `UnsignedFramesRefused` (a `CoseFailure`, code `rejected`). A sealed refusal is opened and reaches you as the `CratestackSubscriptionError` it carries (its real `code`, its real status). An **unsigned** non-`2xx` (a status any hop can forge) comes back as a `CratestackSubscriptionError` with code `unsigned_refusal` and its status, and its body is never read, so it can never pass for a server error code. The sealed `fetch` is sent with `redirect: "error"`, and an answer that is `redirected` anyway is refused as a `CoseFailure` with code `rejected`: a hop never gets a signed open. `createSealedFetch` (REST) refuses a call whose `Accept` names `text/event-stream` with a `misuse`, before any `fetch`: it never sealed one correctly. (Through 0.24.0 it refused `application/cbor-seq` too; *unreleased on main (after 0.24.0)* it seals that as a [chain stream](#signed-streams-from-typescript).)

**A cross-origin browser client needs `Access-Control-Expose-Headers: Cratestack-Frames`.** `Cratestack-Frames` is not a CORS-safelisted response header, so `fetch` hides it from a page on another origin unless the server exposes it, and without it every sealed open fails closed with `UnsignedFramesRefused`. CrateStack has no CORS layer of its own (the envelope layer only passes a bodiless `OPTIONS` preflight through), so the app's own CORS layer must add it; with `tower-http` that is `CorsLayer::new().expose_headers([HeaderName::from_static("cratestack-frames")])`. A same-origin page, a native Rust client and a Dart client need nothing.

#### From the Dart client

The generated Dart client never seals; the app's `CratestackHttpTransport` does, as for every call, and **the app opts in**: build the client with `CratestackSubscriptionOptions(sealsSubscriptions: true)` (default `false`). Without it nothing here happens: a subscription opens as a plain `GET` with no `extra`, and an answer without `Cratestack-Frames` is accepted, as before this feature. With it, for a marked subscription the HTTP readers (`sse`, `cborSeq`) put `cratestack.frames` (`unsigned`), `cratestack.route` (`subscribe/<op id>` on RPC, the route template on REST) and `cratestack.contract` (the op's digest, hex, from `cratestackOpContracts`) in `CratestackHttpRequest.extra`, which is never sent on the wire. A transport that seals requests seals the open under them and answers the reader with the stream untouched, `Cratestack-Frames: unsigned` and `Content-Type` included, or with a refusal. It must not add the marker itself: the reader refuses a `2xx` without it, with another value, or of another stream type with a `CratestackSubscriptionException` whose `code` is `unsigned_frames_refused`.

A refusal the transport verified and opened is returned as an ordinary response with `CratestackHttpResponse(opened: true)`, and keeps its real `code` (JSON, or the CBOR it opened to). Any other non-`2xx` is unsigned, a hint any hop can forge: the reader never reads its body, and reports `unsigned_refusal` with the status. With the opt-in, a subscription the schema does not mark, and a `webSocket` or `webTransport` pin (a socket does not go through the transport and is never sealed), throw `streams_unsupported` before anything is connected or sent; `auto` reads `cborSeq`. `unsigned_frames_refused`, `streams_unsupported` and `unsigned_refusal` repeat for the same transport and schema, so the generated riverpod `cratestackSubscriptionRetry` does not retry them. The Flutter bridge does not open a sealed subscription yet.

### How long it lives: `max_signed_stream_life`

One signed open vouches for a stream of unsigned frames, so its life is bounded:

```rust
let layer = EnvelopeLayer::builder(envelope, "my-service", contracts)
    .policy(EnvelopeMode::Required)
    .max_signed_stream_life(std::time::Duration::from_secs(900)) // default: one hour
    .build()?;
```

At the deadline the stream ends with a terminal `unavailable` frame, message `stream lifetime`; the client resubscribes with a fresh signed open (a nonce is single-use) and jittered backoff, since a relay can forge that frame too. The credential's own `exp` applies as well, and the earlier wins. `build` refuses a zero lifetime, and one above `MAX_SIGNED_STREAM_LIFE` (24 hours) with a `Validation` error naming the cap, so a configured lifetime can always be applied.

### What it does not do

- A browser cannot open one over REST (`GET` with a body), and the TypeScript sealer is RPC only, for a chain too. A REST `POST` open is deferred.
- A forged `unavailable` frame (a relay can send one) can make a client resubscribe in a loop: use a jittered backoff.
- Refusal detail is lost once sealed: a client sees the status and the sealed body, not a plain message.
- There is no per-principal cap on concurrent signed streams; front the router with `RateLimitLayer::for_subscriptions`.
- The frames of a marked subscription stay unsigned. A client that asks for a chain gets signed frames instead (*unreleased on main (after 0.24.0)*, see [Signed subscriptions in chain mode](#signed-subscriptions-in-chain-mode)); `@frames(sealed)` and `@frames(chain)` are still refused, because chain mode is the client's opt-in through `Accept` and needs no schema syntax.

## Signed streams (chain mode)

::: warning
**Unreleased on main (after 0.24.0)**, [cratestack#1545](https://github.com/cratestack/cratestack/pull/1545),
the first slice of [#1008](https://github.com/cratestack/cratestack/issues/1008) (ADR 0006 section 6).
This section is the server half. **The Rust client verifies the checkpoints**
([cratestack#1553](https://github.com/cratestack/cratestack/pull/1553), refs
[#1009](https://github.com/cratestack/cratestack/issues/1009); see
[Reading a signed stream](#reading-a-signed-stream-from-the-rust-client)), and so does **TypeScript**
([cratestack#1559](https://github.com/cratestack/cratestack/pull/1559), see
[Signed streams from TypeScript](#signed-streams-from-typescript)). Dart does not (ADR 0006 section 11): it
only recognises tag 48901 and refuses it. A client of your own that asks for a signed stream must check the
chain itself, and one that does not gets items that nothing has authenticated.
:::

A signed request used to have no way to receive a `@stream` answer: it got one buffered, sealed array,
or a sealed `406`. Chain mode lets it ask for the stream itself.

**Opt in with `Accept`.** A signed request whose `Accept` names
`application/vnd.cratestack.cose-seq+cbor-seq` (`COSE_SEQ_MEDIA_TYPE`) gets the answer of a `@stream`
operation, on REST and RPC alike, as the bare cbor-seq items the handler wrote with signed checkpoints
between them. A request that does not ask is answered exactly as before, and a route that does not
stream still answers one sealed message. The answer's `Content-Type` is the cose-seq type, and its
`Cratestack-Payload-Type` is `application/cbor-seq`.

**The chain.** The items are not wrapped, so they stay bare CBOR. The server keeps a running hash and
signs it now and then:

```text
h0 = SHA-256(external_aad)        ; the response binding: this request, this status
hi = SHA-256(h(i-1) || item_i)    ; the item bytes exactly as written
checkpoint = Tag(48901, COSE_Sign1 over [seq, h_seq])         ; the last one: [seq, h_seq, end]
```

A checkpoint is signed under the same AAD that seeds the chain, so one taken from another response, or
from the same request with another status, fails. On a `@stream(resumable)` stream a checkpoint also carries `resume`
(`[seq, h_seq, resume]`), see [Resuming a signed stream](#resuming-a-signed-stream). Tag 48901 is `RPC_STREAM_CHECKPOINT_TAG`; the
unsigned in-band error stays Tag 48900.

**The terminal checkpoint is mandatory.** The last checkpoint carries `end: true`, or the
`RpcErrorBody` when the producer failed. A body that ends without it is truncated. In signed mode it
**replaces** the unsigned `Tag(48900, ..)` sentinel, so a forged error is detectable. A read error,
half an item, a non-CBOR body, or an item that itself leads with tag 48901 also ends in a signed error
checkpoint. If signing itself fails the body simply ends, with no terminal checkpoint, which a verifier
must treat as truncation.

**Cadence.** A checkpoint follows every 64 items, 32 KiB of items or 2 seconds, whichever comes first;
the time limit covers a slow producer, so the layer asks for one without waiting for the next item.

```rust
use std::time::Duration;

use cratestack::StreamCadence;

let envelope_layer =
    cratestack_schema::axum::envelope_layer(envelope, EnvelopeMode::Required, "payments")
        .stream_checkpoint(StreamCadence {
            items: 16,
            bytes: 8 * 1024,
            interval: Duration::from_secs(1),
        })
        .build()?; // a zero limit is refused here
```

`StreamCadence::default()` is the 64 / 32 KiB / 2 s above. The per-operation override
(`@stream(checkpoint: 16|64|256)`) is not built.

**What it needs and what it does not do.**

- **Sign1 only.** A Mac0 envelope's holder could forge the chain, which is what a stream's signature
  is for, so a Mac0 envelope offers no chain sealer and its stream is the sealed `406` as before.
  `CoseEnvelope::chain_sealer(&binding, cadence)` returns `Ok(None)` for it.
- **Deterministic and nonce-free.** Ed25519 and a definite-length encoding of the payload make the same
  stream the same bytes; `seq` belongs to one sealer that `finish` consumes.
- **A custom `ServerEnvelope`** is unaffected: `stream_sealer` defaults to `None`.
- **Not covered yet:** the per-op cadence (`@stream(checkpoint: ..)`, refused by the parser until it exists), chain mode for an unsigned request sealed under a
  `Cratestack-Nonce` and for Mac0, the measured overhead, and chain verification in Dart (the Rust and TypeScript clients
  verify; the shared `conformance/cbor-seq/*48901*` vectors pin how every framer classifies a checkpoint).
  Subscriptions are covered: see [Signed subscriptions in chain mode](#signed-subscriptions-in-chain-mode).

Tests: `crates/cratestack-cose/tests/chain.rs` and
`crates/cratestack-axum/src/envelope_layer/tests/chain*.rs` (the happy path, and a tampered, dropped,
reordered, injected, truncated, wrong-key, forged-error and cross-response item, on REST and RPC).
The verifier in those tests is written from the ADR's formulas alone; the shipped verifier is
`CoseEnvelope::chain_verifier`, below.

### Signed subscriptions in chain mode

*(Unreleased on main (after 0.24.0), [cratestack#1561](https://github.com/cratestack/cratestack/pull/1561), refs [#1020](https://github.com/cratestack/cratestack/issues/1020), ADR 0006 section 6.)*
A subscription can be signed frame by frame. The server, the Rust client and the TypeScript client (RPC only) are built;
**the Dart client still refuses an unmarked subscription over the signed transport** and follows later
([#1020](https://github.com/cratestack/cratestack/issues/1020) stays open for it).

**Opt in with `Accept`, as for a `@stream`.** A signed open (`POST /rpc/subscribe/{op_id}` on RPC, the
sealed `GET` on REST) whose `Accept` names `application/vnd.cratestack.cose-seq+cbor-seq` is answered as
`application/cbor-seq`, and the frames (`ready`, `next`, `err`, `end` and the 15 s keep-alive `null`) are the
chain's items: bare, covered by `Tag(48901)` checkpoints, with a mandatory terminal checkpoint, under the open's
response binding. No schema syntax is added; `@frames(chain)` stays reserved.

- **It works for both kinds.** A subscription marked `@frames(unsigned)` and one that is not are both served in
  chain mode when asked. The unmarked one used to be a sealed `406`.
- **Unchanged:** a signed open that does not ask for a chain behaves as [above](#signed-subscriptions-frames-unsigned)
  (a marked subscription streams unsigned frames, an unmarked one is a sealed `406`), SSE stays unsigned, and the
  signed-stream lifetime (`max_signed_stream_life`) and the principal mapping apply as for an unsigned-frames open.
- **Sign1 only.** A Mac0 envelope gets the sealed `406`, as for a `@stream`.
- **Checkpoints are time-based.** A subscription can be idle, so the 2 s interval of `StreamCadence` is what keeps it
  verifiable. The chain arms the interval when an item is sealed without a checkpoint and checkpoints when it
  passes with no item arriving, so keep-alives, which are chain items, are covered while a subscription is quiet.
  The `ready` frame is checkpointed **at once**, so a client's open does not wait out the interval.

**From the Rust client.** With an envelope that can sign a chain (Sign1 and the CBOR codec), `Auto` and `CborSeq`
read an **unmarked** subscription as a chain, verified incrementally and released per
[`StreamConsumption`](#reading-a-signed-stream-from-the-rust-client) (`Verified` by default). A subscription marked
`@frames(unsigned)` keeps its documented unsigned frames. `Sse` pinned on an unmarked subscription, a WebSocket or
WebTransport pin, REST on `wasm32`, and a Mac0 or JSON-codec client are still
`EnvelopeError::StreamsUnsupported`, with nothing sent.

The subscription ends only when the terminal checkpoint verified. A cut right after an `end` frame is
`EnvelopeError::StreamIncomplete`, a broken chain is `EnvelopeError::Unverified`, and a downgrade to plain
`application/cbor-seq` is `EnvelopeError::Unsigned`.

**From the TypeScript client.** *(Unreleased on main (after 0.24.0), [cratestack#1562](https://github.com/cratestack/cratestack/pull/1562), refs [#1020](https://github.com/cratestack/cratestack/issues/1020).)*
The sealer of [`createSealedSubscriptions`](#from-the-typescript-client) gains `chainFetchFor(target, fetch)`, the
sealed `fetch` for this open, and the generated reader uses it for a subscription the schema does **not** mark
`@frames(unsigned)`. Nothing changes at the call site: the runtime is built as for a marked subscription, and
`client.procedures.<name>(..)` yields the frames.

- **Which transports pick it.** `"auto"` and `"cbor-seq"`. The open is the sealed `POST` of the input's CBOR with
  `Accept: application/vnd.cratestack.cose-seq+cbor-seq`, and the reader gets plain `application/cbor-seq` whose frames
  were released only after the checkpoint that covers them verified.
- **No verification code in TypeScript.** `chainFetchFor` reuses `CoseClient.openStream` through the same
  `verifiedStream` as [`createSealedStreamLink`](#signed-streams-from-typescript): the verifier is the Rust
  `ChainVerifier` (WASM or napi). A tampered, dropped, reordered or injected frame, a checkpoint of another response,
  and a body cut before its terminal checkpoint error the body with `CoseFailure` `rejected`. More than 16 MiB without
  a checkpoint is refused, as for a `@stream`.
- **The subscription ends when the body does.** The generated reader does not stop at the `end` frame: it ends when the
  body ends, which is after the terminal checkpoint verified. A stream cut right after `end` is an error, never a clean
  end. A producer that failed delivers its signed error as the error.
- **A downgrade is rejected.** Any `2xx` that is not the signed stream, a plain `application/cbor-seq` and one marked
  `Cratestack-Frames: unsigned` included, is refused with `CoseFailure` `rejected`. An unsigned refusal is still
  `unsigned_refusal`, and a sealed one reaches you with its real code.
- **Still refused, with nothing sent.**
  - An `"sse"` pin on an unmarked subscription (a chain is `application/cbor-seq`): `streams_unsupported`.
  - A socket pin (`"websocket"`, `"webtransport"`): `streams_unsupported`.
  - A sealer without `chainFetchFor` (one that predates it, or one you wrote): `streams_unsupported`.
  - A Mac0 client: `CoseFailure` `misuse` (a Mac0 holder could forge a chain).
  - A REST route: `CoseFailure` `misuse`. The sealed open there is a `GET` with a body, which `fetch` cannot send
    ([cratestack#1407](https://github.com/cratestack/cratestack/issues/1407)), so TypeScript reads a subscription chain
    over `transport rpc` only. The Rust client sends the REST open on native targets.
- **Unchanged.** A subscription marked `@frames(unsigned)` keeps its unsigned frames over `"sse"` or `"cbor-seq"`
  (`fetchFor`), and a runtime with no `subscriptions.seal` is untouched.

Tests: `crates/cratestack-axum/src/envelope_layer/tests/signed_subscription_chain.rs` and
`signed_subscription_chain_attacks.rs` (the happy path, `ready` checkpointed at once, an idle subscription
checkpointed by the clock, tamper, drop, reorder, inject, truncation at every cut, a replay under another request,
Mac0), and `crates/cratestack-api/tests/cose_client_stream_support/chain_cases.rs` (the generated Rust client on REST
and RPC, both consumption modes); for TypeScript, `packages/cratestack-cbor/tests/sealed-subscription-chain.test.ts` (the real
verifier over the shared `chain.json` vectors: the happy path, every tamper and cut, Mac0 and REST refusal, downgrades) and
`crates/cratestack-client-typescript/tests/js/subscriptions-sealed/sealed.test.ts` (the generated reader against a fake
sealer).

### Resuming a signed stream

::: warning
**Unreleased on main (after 0.24.0)**, [cratestack#1556](https://github.com/cratestack/cratestack/pull/1556),
refs [#1019](https://github.com/cratestack/cratestack/issues/1019) (ADR 0006 section 6). The server and schema
half landed first. Since [cratestack#1563](https://github.com/cratestack/cratestack/pull/1563) the generated `ProcedureRegistry` hands a producer its cursor
([What a generated producer writes](#what-a-generated-producer-writes)) and the **Rust client** resumes
([Resuming from the Rust client](#resuming-from-the-rust-client)). The **TypeScript client** resumes too, since
[cratestack#1567](https://github.com/cratestack/cratestack/pull/1567)
([Resuming from the TypeScript client](#resuming-from-the-typescript-client)). Dart does not send the header yet;
see [what is not built yet](#what-is-not-built-yet).
:::

A sync that dies at 80% should resume at 80%. A procedure marked `@stream(resumable)` promises that its producer
can restart from a cursor. The server then keeps **no state**: it signs the cursor into the checkpoints it already
sends, and accepts one of them back.

```cstack
procedure ticks(args: TickerArgs): Tick[]
  @allow(auth() != null)
  @stream(resumable)
```

**Grammar.** `@stream` and `@stream(resumable)` (spaces inside the parentheses are allowed) are the only forms.
Refused at compile time: `@stream(checkpoint: 16|64|256)` ("not supported yet", the per-op cadence is planned),
any other argument (the message names `@stream(resumable)`), `@stream()`, a repeat of `@stream` in any spelling
("more than one @stream"), and everything a bare `@stream` refuses: a procedure that does not return a list,
`@isolation`, `@device_auth`, `@mcp(tool)`, a subscription procedure and computed-bearing items. The one reader is
`cratestack_core::schema::parse_stream_attribute`; `Procedure::is_stream` and `Procedure::is_resumable_stream`
replace matching the attribute's text. The generated server module gains `RESUMABLE_STREAMS`, the op keys of the
resumable procedures, which the generated `envelope_layer` passes to the layer
(`EnvelopeLayerBuilder::resumable_streams(..)` for a hand-built one). An op with no row is not resumable. Declaring
the attribute moves the op's contract digest (its text is part of the digest) and changes no client signature.

**The wire.** A checkpoint of a resumable stream carries `resume`: `[seq, h_seq, resume]`, the terminal one still
`[seq, h_seq, end]`. To resume, the client sends the last checkpoint it verified in a request header:

```http
POST /rpc/procedure.ticks HTTP/1.1
Accept: application/vnd.cratestack.cose-seq+cbor-seq
Cratestack-Resume: <base64url, no padding, of #6.48901(COSE_Sign1)>
```

The server checks **its own signature** on that checkpoint, then continues the chain: the running hash and the item
count start at the checkpoint's `h_seq` and `seq`, and the new checkpoints are signed under the **resumed
request's** binding (so a verifier holding `h_seq` continues the same hash). The header value is at most 8 KiB
(`MAX_HEADER_BYTES`); a longer one is refused like any other bad checkpoint. A request without the header is an
ordinary stream from the top.

**Which requests may carry it.** All of these at once: the route is in `RESUMABLE_STREAMS` (and is not a
subscription), the request is **signed** and asked for the chain in `Accept`, and the header appears once. REST
and RPC share the code path. A request that fails one of them is a `400` before the handler runs:

| Request | Answer |
| --- | --- |
| a route that is not `@stream(resumable)` | `400`, "this operation cannot be resumed: only a `@stream(resumable)` procedure accepts `Cratestack-Resume`" |
| a signed request whose `Accept` does not name `application/vnd.cratestack.cose-seq+cbor-seq` | `400`, "`Cratestack-Resume` needs a signed stream" |
| an **unsigned** request (answered with the layer's plain `400`) | `400`, "`Cratestack-Resume` resumes a signed stream only: sign the request" |
| anything else that fails (below) | `400`, one message |

**One refusal for every failure.** Every other cause gets the same sealed `400`, "`Cratestack-Resume` is not a
resumable checkpoint this server issued to you for this request", so the answer never says why or whose
checkpoint it was: an empty, malformed, oversized or repeated header, a forged or tampered checkpoint, a
checkpoint signed by a registered **client** key, one issued to **another principal**, one of another operation,
path parameters, query or contract, a **terminal** checkpoint, and a checkpoint with no cursor. A Mac0 envelope,
or a signer that cannot give its own verification key (`ServiceKeySigner`, a custom `CoseSigner` that does not
implement `own_verify_key`), serves streams but cannot resume them, and gets the same refusal.

**Binding.**

- **Own key only.** The checkpoint is verified with `CoseSigner::own_verify_key` (`Ed25519Signer`, `P256Signer` and
  `ExternalSigner` implement it), never the resolver of request keys, so a registered client cannot mint a checkpoint.
- **Same request shape.** A checkpoint was signed under the digest of the request it answered, and a resumed
  request is a new one. So `resume` carries the original request's kind, digest and status inside the signed
  payload, and every other element (audience, method, route, path parameters, query, contract, payload type) comes
  from the resumed request. A checkpoint resumes the same operation with the same parameters and contract, and a
  resume under another accepted contract digest is refused: the client restarts.
- **Same principal.** The layer adds the principal the mapper gave the first request: `resume` is
  `[principal, cursor]`, and another principal's checkpoint is refused as above.
- **Only the cursor of an intermediate checkpoint.** All intermediate checkpoints are resumable, not only the last
  one the server sent (the client may have lost the later ones). A cursor longer than `MAX_CURSOR_LEN` (2048 bytes)
  is not noted, so that checkpoint carries none.

**What a producer does (a hand-written handler).** The handler of a resumed request finds `cratestack_core::ResumeFrom { seq, cursor }` in
its request extensions. It is trusted (server-signed for this principal and request), so a handler restarts from
the cursor without validating it as client input; `seq` is the items the client already verified, so the first new
item is number `seq + 1`. A resumable handler puts `cratestack_core::ResumeCursors::new(|item| ..)` in its
response extensions, a function from an encoded item's bytes to its cursor (a keyset producer returns its sort key),
so the next checkpoints carry cursors. A handler that ignores `ResumeFrom` restarts from the top: the chain still
verifies and the client sees repeats, because the layer cannot tell. The handler runs the normal policies again, so
authorization is re-evaluated; a cursor that no longer applies is the producer's to refuse.
`StreamSealer::note_resume` and `ServerEnvelope::{open_resume, resumed_stream_sealer}` are defaulted, so no existing
implementor changes.

**Verifiers.** A checkpoint payload may now be `[seq, h_seq, resume: bstr]`. The Rust `ChainVerifier` accepts it as
an ordinary checkpoint; a TypeScript or Dart verifier must do the same when it verifies chains.

#### What a generated producer writes

*(Unreleased on main (after 0.24.0), [cratestack#1563](https://github.com/cratestack/cratestack/pull/1563), refs [#1019](https://github.com/cratestack/cratestack/issues/1019).)*
A generated service needs no hand-written layer plumbing. For a `@stream(resumable)` procedure the generated
`ProcedureRegistry` trait has **two** methods, and REST and RPC share the one generated dispatch:

```rust
// procedure ticks(args: TickerArgs): Tick[]  @stream(resumable)
fn ticks(
    &self,
    db: &Cratestack,
    ctx: &CratestackContext,
    args: ticks::Args,
    resume: Option<cratestack::ResumeFrom>, // after `args`, before `_authorized`
    _authorized: ticks::Authorized,
) -> impl Stream<Item = Result<ticks::Item, CratestackError>> + Send;

/// The cursor valid after `item`, or None when it has none.
fn ticks_cursor(item: &ticks::Item) -> Option<Vec<u8>>;
```

- **`resume`** is `Some(ResumeFrom { seq, cursor })` when the request continues a stream the client verified up to a
  checkpoint: yield only the items after the one whose `<name>_cursor` gave `cursor` (a keyset read, not an offset).
  It is trusted, as above. A producer that ignores it restarts from the top, the chain still verifies and the client
  sees repeats.
- **`<name>_cursor(item)`** is **required** (not defaulted), so a resumable procedure cannot silently be
  non-resumable. It reads the cursor off an item, for instance its keyset key. The generated dispatch hands the layer
  `cratestack_axum::resume_cursors_for::<Item>(<name>_cursor)`, a `ResumeCursors` that decodes each sealed CBOR item
  back to the item type and calls it, so the checkpoints carry cursors. An item that does not decode to the item type
  (a compact wire rewrite) has no cursor, so a checkpoint after it is not resumable: refusing a resume is safe, minting
  a wrong cursor is not.
- **Breaking, for the implementors of an existing `@stream(resumable)` procedure only.** Add the `resume` parameter
  and the `<name>_cursor` function. A bare `@stream` procedure and every generated client signature are unchanged
  (the attribute adds no wire type).

#### Resuming from the Rust client

*(Unreleased on main (after 0.24.0), [cratestack#1563](https://github.com/cratestack/cratestack/pull/1563).)* With the `cose` feature of `cratestack-client-rust` and a Sign1
envelope, the client keeps what it verified and sends it back. Resuming is a property of the runtime client, not
of a generated method signature, so you build a client for the repeated call:

```rust
use cratestack_client_rust::{ResumeToken, ResumeTracker};

// 1. Record the resumable checkpoints of every signed stream this client reads.
let tracker = ResumeTracker::new();
let runtime = CratestackClient::cbor(config).with_envelope(envelope)?.with_resume_tracker(&tracker);
// ... read the stream; it drops after the checkpoint at item 80 ...

// 2. Read the latest verified checkpoint once the stream failed or ended.
let token: ResumeToken = tracker.latest().expect("a verified checkpoint");
assert_eq!(token.seq(), 80);

// 3. Repeat the same call (operation, arguments, identity) on a client that resumes from it.
let runtime = CratestackClient::cbor(config).with_envelope(envelope)?.resuming(token);
// the stream yields items 81.. and its chain verifies
```

- **`ResumeTracker`** (`client.with_resume_tracker(&tracker)`) records the latest resumable verified checkpoint of every
  signed stream. A checkpoint is recorded after the items it covers were handed to the receiver, which may not have read
  them yet: read `latest()` once the stream failed or ended, and a caller that stops early compares `ResumeToken::seq()`
  with the items it consumed.
- **`ResumeToken`** has `seq()` (the items it covers), `header_value()` (the `Cratestack-Resume` value), and
  `checkpoint()` / `ResumeToken::from_checkpoint(..)` to keep one across a restart. `from_checkpoint` checks nothing:
  the server refuses a checkpoint it did not sign for the call.
- **`client.resuming(token)`** sends `Cratestack-Resume` on the signed streams that client reads and verifies the
  continuation from the token's count and hash, so a resumed chain **keeps verifying**: a tampered, dropped or
  reordered item in the rest is rejected as before. It works on the generated REST `*_streamed` methods and on the RPC
  `call_streaming`. The stream yields the items after the first `seq()`, and a resumed stream is itself resumable
  (give it its own `ResumeTracker`). Use it for the one call that repeats the dropped stream: another operation, query
  or principal is refused.
- **Refused by the server, end to end.** A forged checkpoint, a checkpoint of another operation, and the header on a
  procedure that is not `@stream(resumable)` (its message says it "cannot be resumed") all fail the stream with the
  `400` of the table above, and no item is yielded.
- **`cratestack-cose`** (for a client of your own): `ChainVerifier::resume_checkpoint()` returns the latest verified
  `ResumeCheckpoint { frame, seq, hash }`, and `CoseEnvelope::resumed_chain_verifier(bind, &checkpoint)` is a verifier
  whose hash and count continue the dropped stream under the resumed request's binding.

Tests: `crates/cratestack-api/tests/cose_client_resume_rest.rs` and `cose_client_resume_rpc.rs` (a stream dropped at 80
of 100 resumes with items 81 to 100 exactly and the chain verifies; a resumed stream is resumable in turn; the three
refusals), `crates/cratestack-cose/tests/chain_resume_verify.rs`, and the codegen tests in `cratestack-macros`.

#### Resuming from the TypeScript client

*(Unreleased on main (after 0.24.0), [cratestack#1567](https://github.com/cratestack/cratestack/pull/1567), refs [#1019](https://github.com/cratestack/cratestack/issues/1019).)*
`@cratestack/cbor/cose` (Node and browser) resumes a dropped signed stream as the Rust client does. The hash and the
count are the shared Rust verifier's (through the napi addon or WASM); TypeScript only moves the checkpoint and
base64url-encodes it. A `resume: { tracker?, from? }` option is taken by `createSealedStreamLink` (RPC),
`createSealedFetch` (REST) and `sealedFetch`; it is a property of the link, not of a generated method signature.

```ts
import {
  createSealedStreamLink,
  ResumeToken,
  ResumeTracker,
} from "@cratestack/cbor/cose";

// 1. Record the resumable checkpoints of every signed stream this link reads.
const tracker = new ResumeTracker();
const first = new CratestackRpcRuntime(origin, {
  links: [createSealedLink({ cose, contracts: OP_CONTRACTS })],
  streamLinks: [createSealedStreamLink({ cose, contracts: OP_CONTRACTS, resume: { tracker } })],
});
try {
  for await (const tick of first.stream<Tick>("procedure.ticks", { count: 100 })) { /* verified */ }
} catch {
  // the connection dropped
}

// 2. Take the latest checkpoint that verified (after the stream failed or ended).
const token: ResumeToken | undefined = tracker.latest();

// 3. Repeat the same call (operation, arguments, identity) on a link that resumes from it.
if (token !== undefined) {
  const again = new CratestackRpcRuntime(origin, {
    links: [createSealedLink({ cose, contracts: OP_CONTRACTS })],
    streamLinks: [
      createSealedStreamLink({ cose, contracts: OP_CONTRACTS, resume: { tracker, from: token } }),
    ],
  });
  for await (const tick of again.stream<Tick>("procedure.ticks", { count: 100 })) { /* items after token.seq */ }
}
```

- **`ResumeTracker`** (`latest()`) keeps the latest resumable checkpoint that verified, and records it only after the
  items it covers were handed to the stream's reader, which may not have read them yet: read `latest()` once the
  stream failed or ended. A caller that stops early compares `token.seq` with the items it consumed.
- **`ResumeToken`** has `seq` (the items it covers), `headerValue()` (the `Cratestack-Resume` value, base64url without
  padding), `checkpoint` (a `CoseResumeCheckpoint`, `{ frame, seq, hash }`) and `ResumeToken.fromCheckpoint(..)` to
  keep one across a restart. `fromCheckpoint` checks nothing: the server refuses a checkpoint it did not sign for the
  call, and the verifier one with another count or hash. `RESUME_HEADER` is `cratestack-resume`.
- **`resume.from`** sends `Cratestack-Resume` and seeds the verifier from the token's count and hash, so a resumed
  chain **keeps verifying**; the stream yields only the items after `seq`, and is resumable in turn (give it a
  tracker). A continuation that is not the one asked for ends the stream with `CoseFailure` `rejected`; `from` on a call
  that asks for no signed stream is `misuse`. The server's refusals are the `400`s above (a forged or other-operation
  checkpoint, a procedure that is not `@stream(resumable)`).
- **The pieces, for a transport of your own.** `CoseStreamOpener.resumeCheckpoint` is the latest checkpoint that
  verified and carried a resume token (`{ frame, seq, hash }`, or `undefined`), and `client.openStream(binding,
  sealedRequest, status, type, resume)` takes one back as its optional last argument (`@cratestack/cbor-node` and
  `@cratestack/cbor-web`; `CoseResumeCheckpoint` is in `@cratestack/ts-types`). A malformed object is `misuse`.
- **Not wired:** `createSealedSubscriptions` takes no `resume` option, so a subscription read as a chain does not
  resume. Dart still does not resume.

Tests: `packages/cratestack-cbor/tests/` against the napi verifier, and the `resume` section of the shared
`chain.json` vectors (a dropped stream, the kept checkpoint, the resumed request and its continuation, negative
continuations), which the Rust, napi, WASM and TypeScript conformance suites check.

#### What is not built yet

- **The Dart client** does not send `Cratestack-Resume`, so there is no resume call surface there; Dart verifies no
  chain. TypeScript resumes streams, not subscriptions (`createSealedSubscriptions` is not wired). No generated
  client changes shape.
- **`@stream(checkpoint: N)`**, resuming unsigned streams, and keyset producers over `@@paged` (the producer writes its
  own keyset). MCP is exempt (ADR 0002 D5).

#### Risks that are documented, not closed

- **No expiry.** A checkpoint never expires: a client can resume from an old one as long as the key, principal,
  operation and parameters match. A time bound would need a clock claim in the payload, which is not added.
- **The header is not in the signed binding.** `bound_headers` is a fixed two-element array, and adding to it is a
  binding version bump. An on-path party could swap the header for another checkpoint of the same principal,
  operation and query. The effect is a different resume position, which the client's verifier rejects (the first new
  checkpoint does not continue the hash it holds), so it is a denial and not a forgery. Stripping the header
  restarts the stream from the top, which the client detects too (the first checkpoint is not `seq + n`). This only
  holds for a client that verifies the chain.

Tests: `crates/cratestack-axum/src/envelope_layer/tests/resume.rs` and `resume_refusals.rs` (REST and RPC: resume
at 80% of 100 items, twice, at the end, every refusal above), `crates/cratestack-cose/tests/chain_resume.rs`,
`chain_resume_verify.rs`, and the grammar tests `tests_stream_resumable.rs` in `cratestack-parser`.

### Reading a signed stream from the Rust client

*(Unreleased on main (after 0.24.0), [cratestack#1553](https://github.com/cratestack/cratestack/pull/1553), refs [#1009](https://github.com/cratestack/cratestack/issues/1009).)*

A Rust client holding a **Sign1** envelope (and the CBOR codec) reads a `@stream` answer through
`CratestackClient::post_list_streamed`, the generated REST `<procedure>_streamed` and
`RpcClient::call_streaming`. Each seals the request like any call, asks for
`application/vnd.cratestack.cose-seq+cbor-seq`, and verifies the chain as the bytes arrive. Nothing
changes in the call site; the items come out of the same bounded channel.

**Behaviour change.** Through 0.24.0 these calls failed locally with `EnvelopeError::StreamsUnsupported`
for any envelope. Now only a **Mac0** envelope (its holder could forge a chain) or a non-CBOR codec
still does, before anything is sent. Code that relied on the refusal now sends the request. A
`@stream` the server answers in plain `application/cbor-seq` (it was not asked to sign, or a proxy
stripped the signing) is `EnvelopeError::Unsigned`, never read as items. Compact keys do not apply: a
signed stream is always named.

**Two consumption modes**, chosen on the client:

```rust
use cratestack_client_rust::StreamConsumption;

let client = client.with_stream_consumption(StreamConsumption::Optimistic);
```

| Mode | An item is yielded | A failure shows as |
| --- | --- | --- |
| `Verified` (the default) | only after the checkpoint covering it verified, so at most one checkpoint interval late (64 items, 32 KiB or 2 s by server default) | a terminal `Err`; nothing from the interval it broke in was yielded |
| `Optimistic` | at once, as it is decoded | a terminal `Err` at the first failing checkpoint, or at the end of the body. **Every item yielded since the last checkpoint is then forged**: roll back what you did with them (a transaction per checkpoint window fits) |

`Verified` holds at most 16 MiB of items that no checkpoint has covered; a server that sends more
without a checkpoint fails the stream with `ClientError::InvalidResponse`.

**What is rejected, in both modes.** A tampered, dropped, reordered or injected item (found at the next
checkpoint), a checkpoint from another response, status or key, a checkpoint whose `seq` does not
advance, an unsigned `Tag(48900)` error item, and bytes after the terminal checkpoint are all
`EnvelopeError::Unverified`, the coarse error of ADR 0006 section 10. A body that ends without its
terminal checkpoint, or inside an item, is the new `EnvelopeError::StreamIncomplete` (code
`envelope_stream_incomplete`): a stream cut short is never a short success. A producer failure signed
into the terminal checkpoint is reported after the items it covers.

**The verifier is reusable.** `CoseEnvelope::chain_verifier(bind)` returns a `ChainVerifier`, the
incremental counterpart of `ChainSealer`. It frames nothing: feed it one framed item at a time and it
answers with a `ChainFrame`, either `Item` (hashed, not yet authentic) or `Checkpoint(Checkpoint)`
(`Covers(n)`, or `Terminal { covered, end }` with a `ChainEnd` of `Complete` or `Failed`). Failures
are `ChainError` (`Incomplete`, `Mismatch`, `Sequence`, `BadSignature`, `Malformed`, `UnsignedError`,
`Trailing`, `Backend`). To split a body into frames, `cratestack_core::rpc::StreamFrameKind` classifies a
framed item by its leading tag (`Item`, `Error` for 48900, `Checkpoint` for 48901; a COSE_Sign1 item
leads with tag 18 and stays an item), and `CborSeqChunkDecoder::feed_frames` returns the classified
frames.

**Not covered.** Dart verifies no chain and asks for no signed stream: the Dart HTTP adapter refuses a checkpoint.
TypeScript verifies one now ([Signed streams from TypeScript](#signed-streams-from-typescript)), over the WASM and napi
exports of the verifier. The Flutter FFI decoder frames and classifies but does not verify, and the runtime
`execute_streamed` path still refuses an envelope. A subscription is read as a chain by the Rust client and, over RPC, by TypeScript
([Signed subscriptions in chain mode](#signed-subscriptions-in-chain-mode)).

## Limits

- **Streams cannot be sealed** through 0.24.0. On `main` chain mode *(unreleased on main (after 0.24.0))*
  signs a `@stream` answer for a request that asks for it (see [Signed streams](#signed-streams-chain-mode)),
  and the Rust client verifies the checkpoints ([Reading a signed stream](#reading-a-signed-stream-from-the-rust-client));
  so does TypeScript ([Signed streams from TypeScript](#signed-streams-from-typescript)); Dart does not ([#1009](https://github.com/cratestack/cratestack/issues/1009) stays open for it and the Flutter FFI decoder). Otherwise a signed request gets
  `Accept` of sealable types only (never a stream), so a `@stream` op answers with one buffered, sealed array; a
  signed subscription is a sealed `406` before its handler runs, **unless** the schema marks it
  `@frames(unsigned)` (since 0.20.4; see [Signed subscriptions](#signed-subscriptions-frames-unsigned)),
  which the generated clients open signed, **or** the open asks for a chain *(unreleased on main (after 0.24.0))*
  ([Signed subscriptions in chain mode](#signed-subscriptions-in-chain-mode)). Otherwise only an unsigned request under `Optional` streams (plain), so give such subscriptions
  `Optional` or `Off` in the policy.
- **Responses are re-buffered** to be sealed, up to `MAX_RESPONSE_REBUFFER_BYTES` (8 MiB);
  a longer one becomes a sealed `500`. *(Unreleased on main, [cratestack#1527](https://github.com/cratestack/cratestack/pull/1527).)*
  `CoseEnvelope` no longer copies the payload into the sealed message (see
  [`seal_response_shared`](#sealing-without-copying-the-payload-seal-response-shared)); before that,
  and for a custom `ServerEnvelope` that does not override it, the payload is copied once.
- **A semantic change with no shape change is not caught.** The digest covers what decodes, so an
  `Int` field that switches from major to minor units, or a validator that changes what a value
  means, leaves it alone. Change the op, or add a new one, when meaning changes.
- **A signed `/rpc/batch` binds the whole-contract digest** (`CLIENT_CONTRACT_SHA256_BYTES`), and is
  accepted only when it equals the server's current one, so any client-facing change (a new op, an
  edit to any op, locked or not) refuses a signed batch from an older client with the `426`.
  Per-frame digests are a follow-up.
- **A claim object has no freshness or replay check.** It is a different format from the envelope
  (see [Claim objects](#claim-objects)): the crate verifies the signature and leaves `exp`, `aud`
  and `cti` to your code. *(Since 0.17.0, [cratestack#1231](https://github.com/cratestack/cratestack/issues/1231).)*
- **One envelope per layer**, up to the composite. Through 0.24.0 a router accepting Sign1 devices
  and Mac0 services at once was not possible; *(unreleased on main (after 0.24.0))* use
  [`CompositeEnvelope`](#sign1-devices-and-mac0-services-on-one-router). Under it, a response to an
  unsigned request is a `500` unless `.unsigned_reply(..)` is set.
- **Clients do not store the server's pins, and Dart does not fetch the key set.** The key set is published and the
  pins are carried in the enrolment response *(unreleased on main (after 0.24.0))*, but no generated client
  stores the pins ([#1012](https://github.com/cratestack/cratestack/issues/1012)
  is open); the Rust client has `fetch_pinned_server_keys` and TypeScript has `fetchPinnedServerKeys` (and
  `pinnedServerKeys` for bytes) for code of your own, Dart has neither; see
  [Publishing the server's keys and pinning them](#publishing-the-servers-keys-and-pinning-them).
- **The generated clients carry no signing code of their own.** ADR 0006 §11 has Dart and
  TypeScript use the Rust implementation rather than a second one, so a Dart or Flutter app seals
  through [`cratestack_cbor`](#the-dart-client) (since 0.15.4,
  [cratestack#1151](https://github.com/cratestack/cratestack/issues/1151)) and a TypeScript app
  through [`@cratestack/cbor/cose`](#the-typescript-client) (since 0.19.4,
  [cratestack#1010](https://github.com/cratestack/cratestack/issues/1010)). The Flutter runtime
  mirror seals and opens unary calls *(unreleased on main (after 0.24.0))*, see
  [the FFI runtime](#the-rust-client); its streams are refused. TypeScript seals `stream()` through `createSealedStreamLink`, and neither Dart nor
  TypeScript verifies a trust chain.
- **A version 2 server refuses binding version 1** (0.15.0 peers), with no opt-in: upgrade the
  server and its clients together. Any future change to the AAD bumps the version again.
- **A signer is recorded, not authenticated**, unless you wrap your provider in `CoseAuthProvider`
  *(since 0.16.0, cratestack#1077)*. Device keys authenticate only with `authenticate_devices(true)`;
  see [Authenticate a signer](#authenticate-a-signer).

## Read next

1. [ADR 0006](/internals/cose-envelope-adr) for the envelope, the AAD layout and the threat model
2. [Idempotency](./idempotency) and [Rate limiting](./rate-limiting), which key on the principal the layer inserts
3. [Auth provider](./auth-provider) for identity, which the envelope does not decide
4. [Claim objects](#claim-objects) for a signed payload that is delivered later, outside any request
