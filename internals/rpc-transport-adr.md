---
title: "ADR 0005: RPC Binding for `transport rpc` Schemas"
description: Per-schema RPC generation style with HTTP unary, batch, and content-negotiated streaming; uniform RpcErrorBody on every error path; WS binding and subscriptions designed but pending a concrete use case.
---

# ADR 0005: RPC Binding for `transport rpc` Schemas

## Status

Accepted. HTTP surface shipped on `main` across PRs #20–#24, slated for the next minor release.

**Amended 2026-11-15 (cbor-seq subscription binding)** *(since 0.20.3, [cratestack#1001](https://github.com/cratestack/cratestack/issues/1001))*. Subscriptions later shipped over SSE, WebSocket and WebTransport. This amendment adds a fourth binding, `application/cbor-seq` over plain HTTP. See [Amendment: the cbor-seq subscription binding](#amendment-the-cbor-seq-subscription-binding).

## Date

2026-05-15

## Context

The original [core architecture ADR](./core-architecture-adr) committed to "HTTP REST only" + "No RPC transport in v0" — see its "RPC binding addendum" for the supersession note. That position served the bootstrap slice well, but as the framework grew it left three real gaps that REST does not address cleanly:

1. **Batching.** Doing N writes in one round-trip without re-implementing per-route batch shapes for every model.
2. **Streaming.** A clean way to ask "give me this list as it's produced" rather than buffer-then-return.
3. **Subscriptions** (future). Long-lived push channels for `ModelEvent<X>` fan-out.

The simplest framing that doesn't compromise the REST binding is to treat REST and RPC as **two generation styles**, one per `.cstack` schema. The macro emits exactly one binding's worth of routes, descriptors, and client surface — there is no runtime flip and no schema runs both. A schema's `transport` directive picks the style up-front; everything else (auth, codecs, policy, idempotency, models, procedures, audit) is unchanged.

This ADR captures the decisions made implementing that, in the order they had to be settled.

## Decision

### Generation style is a schema-level choice

`.cstack` schemas declare their binding via a top-level directive:

```cstack
transport rpc
```

Defaults to `rest` when omitted (back-compat with everything written before the directive existed). The parser surfaces it on `Schema.transport: TransportStyle`. The macro branches on it at emission time:

- `transport rest` → existing REST router (per-model `/users`, `/users/{id}`, etc., per-procedure `/$procs/<name>`).
- `transport rpc` → `rpc_router` mounting `POST /rpc/{op_id}` + `POST /rpc/batch`.

Exactly one of `ROUTE_TRANSPORTS: &[RouteTransportDescriptor]` or `OPS: &[OpDescriptor]` is non-empty for any given schema; the other is emitted empty so downstream code can introspect uniformly. Client codegen branches on `TRANSPORT_STYLE` so generated SDKs ship one client's worth of code, not both.

**Rejected alternative.** Mount both bindings on the same schema so users get REST *and* RPC for free. Rejected because the two bindings have different semantic contracts for errors (status codes vs `RpcErrorBody`), idempotency (header vs per-frame field), and cancellation (close conn vs `Cancel` frame). Trying to keep both consistent in one runtime invites subtle "works on REST, breaks on RPC" bugs and forces every client SDK to ship dual code paths.

### Op identity in the URL, not the body

Every callable in an RPC schema gets a stable dotted id:

| Schema construct | Op id | Kind |
|---|---|---|
| `model User { ... }` | `model.User.list` | `Unary` |
| `model User { ... }` | `model.User.get` | `Unary` |
| `model User { ... }` | `model.User.create` | `Unary` |
| `model User { ... }` | `model.User.update` | `Unary` |
| `model User { ... }` | `model.User.delete` | `Unary` |
| `procedure foo(...)` | `procedure.foo` | `Unary` |
| `procedure foo(...): X[]` | `procedure.foo` | `Sequence` |
| `model User { ... } @@subscribe(...)` (future) | `model.User.subscribe` | `Subscription` |

The op id appears in the URL (`POST /rpc/model.User.list`), not the body. This is deliberate:

1. nginx, CDNs, and HTTP tracing tools work per-route without parsing payloads.
2. `curl http://.../rpc/model.User.list -d '...'` is a debuggable artifact in tickets and runbooks.
3. Per-op metrics fall out of standard HTTP middleware.

**Rejected alternative.** `POST /rpc` with `{op, input}` in the body, more uniform with batch/WS frames. Rejected for operability — losing per-route routing in nginx/CDNs is a real cost that uniformity doesn't justify.

### One handler per verb, RPC dispatcher delegates via constructed extractors

The RPC dispatcher does **not** duplicate handler logic. Each dispatch arm:

1. Decodes the RPC body into a typed input from `cratestack-axum::rpc` (`RpcPkInput<Pk>`, `RpcUpdateInput<Pk, UpdateXInput>`, `RpcListInput`).
2. Reconstructs the axum extractor the existing CRUD handler expects (`Path(id)`, `RawQuery(qs)`, `Bytes`).
3. Calls the existing `handle_*` function directly.

No handler refactor. REST and RPC share one code path per verb.

The non-obvious case is `model.<X>.update`: the patch is decoded as the concrete `Update<X>Input` (not `serde_json::Value`), then re-encoded through the same codec before being handed to the existing handler as `Bytes`. The concrete-type round-trip is required because `minicbor-serde` encodes `Option::None` as the CBOR null marker (`0xf6`) but `serde_json::Value::Null` encodes as the CBOR empty-array marker (`0x80`) — round-tripping through `Value` would silently corrupt nullable patch fields. The `list` arm similarly synthesizes a URL query string from the body via `synthesize_list_query` and hands that to the existing list handler.

**Rejected alternative.** Refactor each CRUD handler to expose a `*_rpc_inner` function taking a typed input, with the axum handler as a thin wrapper. Cleaner long-term but a meaningful refactor across three callsites per CRUD verb plus every procedure — and unnecessary for v1 given the dispatcher-side delegation works without it.

### Streaming via content negotiation, not a separate route

`Sequence`-kind ops (list-return procedures today, future `@stream` annotations) stream over the **same** `POST /rpc/{op_id}` route as unary. Clients send `Accept: application/cbor-seq` (or `text/event-stream` for SSE — when implemented); the existing axum handler does the rest via `encode_transport_sequence_result_with_status_for`. No new code path was needed in the RPC dispatcher — the existing 1:1 delegation works.

This is the cleanest part of the design. The framework already had content-negotiated sequence encoding for the REST binding; the RPC dispatcher just inherited it.

**Update, post-`@stream` directive.** At the time this ADR was written, `@stream` annotations were future work. They have since shipped: only procedures explicitly marked `@stream` get a genuinely incremental response (an `async_stream`-driven body, flushed as items are produced). A plain `Sequence`-kind op (an ordinary list-return procedure without `@stream`) still negotiates `Accept: application/cbor-seq` over this same route, but the server fully buffers the response before writing it — content negotiation alone does not imply incremental delivery. See the [RPC transport guide](../guides/rpc-transport#streaming-accept-application-cbor-seq) for the current, `@stream`-scoped behavior.

### Strict batch, no in-batch dependencies

`POST /rpc/batch` decodes a sequence of `RpcRequest { id, op, input, idem? }` frames and emits a sequence of `RpcResponseFrame { id, output?, error? }` in **request order**. `input` and `output` are `RpcFrameValue`, a `serde_json::Value` plus a byte-string arm, so a CBOR `Uuid` or `Bytes` rides a frame losslessly *(since 0.19.6, cratestack#1352; before that they were `serde_json::Value`, which a byte string could not enter)* (so order-only clients can zip without `id` lookup). Three deliberate non-features:

1. **Not transactional.** Each frame runs in its own transaction.
2. **No in-batch dependencies.** A batch like `[create A, update B referencing A.id]` is not supported. The correct shapes are (a) two roundtrips, or (b) a single `@procedure` that owns the composite operation.
3. **Sequential processing in v1.** The design permits parallelization but v1 doesn't implement it — defer until contention is observable.

The `Idempotency-Key` HTTP header is rejected on `/rpc/batch` as ambiguous; idempotency is always per-frame via the `idem` field. A malformed batch envelope returns 400; per-frame errors don't poison the batch (200 with per-frame `error` field).

**Rejected alternative.** A `$ref` mechanism for in-batch frame dependencies. Rejected because encoding workflow into the wire protocol is how RPC frameworks rot — composite operations belong in `@procedure`.

### Uniform `RpcErrorBody` on every error path

Every error that exits the RPC binding — whether raised inside the dispatcher (decode failure, unknown op id) or inside a handler — wire-shapes as:

```json
{ "code": "not_found", "message": "widget 42", "details": null }
```

The `code` field uses **gRPC-style lowercase**: `not_found`, `invalid_argument`, `permission_denied`, `failed_precondition`, `conflict`, `unauthenticated`, `internal`, and reserved `unavailable` / `deadline_exceeded` / `canceled`. Never the REST binding's `SCREAMING_CASE`.

Implementation has two halves:

1. Dispatcher-side errors call `encode_rpc_error(&codec, &headers, &error)` directly — emits `RpcErrorBody` from the start.
2. Handler-emitted errors are post-processed in `rpc_dispatch_inner`: buffer the response body, decode `CratestackErrorResponse` (the REST shape the handler produced), translate the code via `cratestack_error_code_to_rpc_code`, re-encode as `RpcErrorBody`, same HTTP status.

A unit test forces the indirect translation table (`cratestack_error_code_to_rpc_code`) to agree with the direct mapping (`rpc_code(&CratestackError)`) variant-by-variant, so the two can't drift silently.

**Rejected alternative.** Pass an error-encoder strategy into every handler so REST and RPC bindings produce different bodies natively. Cleaner but invasive across every CRUD verb and every procedure handler — and unnecessary given the post-process hop is in-memory, only on error paths, and well-localized.

## Consequences

### Positive

1. **One handler per verb, two bindings.** REST schemas keep working unchanged; RPC schemas get the new shape without forking the handler layer.
2. **HTTP-feature-complete for v1.** Unary, batch, streaming, uniform error shape — all working end-to-end with test coverage at every layer.
3. **Client SDKs ship one binding's worth of code.** No "speak both" complexity downstream.
4. **`OpDescriptor` is a stable introspection surface.** Code generators, OpenAPI-equivalent tooling, and clients can iterate `OPS` without parsing routes.
5. **Streaming was free.** The content-negotiated sequence encoder shipped in the REST binding paid off at the RPC dispatcher with zero new code.

### Negative

1. **Two binding styles to maintain.** Bug fixes in routing, codec negotiation, or auth flow may need to land in two places — though the RPC dispatcher's delegation to existing handlers keeps that surface small.
2. **The `update` patch round-trip costs one encode + one decode per call.** Not measured in practice; assumed negligible against the DB call cost.
3. **Batch errors round-trip through `CratestackErrorResponse` before becoming `RpcErrorBody`.** Same kind of cost, only on the error path.

### Deferred

These are explicit non-features in v1. Each becomes a real ADR when a concrete use case appears.

1. **WebSocket binding + subscriptions.** Wire-side design fully captured (see ["Next cool upgrade"](../architecture/transport-architecture#subscriptions-shipped-over-sse-not-websocket) in the transport architecture). Pending a concrete subscription use case — see below.
2. **In-batch transactional mode.** Each batch frame is its own tx.
3. **Resumable subscriptions.** Even when subscriptions ship, the v1 will be fire-and-forget — no cursors, no replay buffer.
4. **Batch parallelization.** Server processes frames sequentially. The design permits parallelization once contention is observable.
5. **Cross-schema dispatch.** Each schema has its own op registry; mounting two schemas in one binary produces two independent registries under different prefixes.

## Subscriptions are designed but not built — why

Streaming and subscriptions look similar at the wire level (server emits a sequence of frames over time), but their **use-case profiles are very different** and CrateStack's consumer base today reflects that.

Streaming has clear demand:

1. List-return procedures naturally produce finite sequences (audit feeds, paginated reads, search results).
2. Clients can opt in by sending one HTTP header — no protocol upgrade, no long-lived connection state.
3. The encoder already existed for the REST binding.

So streaming shipped without ceremony — it was free.

Subscriptions don't have that profile yet:

1. CrateStack's audit and event-bus consumers today are **server-to-server**. They poll or consume from the audit sink directly; they don't need a WS channel.
2. External clients (mobile apps, browser SPAs) are the natural fit, but **no concrete CrateStack consumer is asking for subscriptions right now**.
3. Implementing them requires new schema syntax (`@@subscribe`), a WS frame loop in the macro-emitted dispatcher, and `CratestackEventBus` per-subscription fan-out with bounded buffers — a real ADR's worth of design effort that should be motivated by an actual user, not by symmetry with streaming.

The wire design from this ADR's §3.4 (the rejected drafts of §3.4 in the local repo `docs/design/rpc-transport.md`) stays as the target; the runtime work waits. **When a concrete subscription use case appears, that becomes its own ADR.** (The number 0006 later went to [COSE envelope modes](./cose-envelope-adr), whose §6 plans a signed cbor-seq subscription binding.)

## Shipping order

| PR | Scope | Status |
|----|-------|--------|
| #20 | `transport` directive + `OpDescriptor` vocabulary | merged |
| #21 | Unary runtime for procedures + `cratestack-axum::rpc` primitives | merged |
| #22 | CRUD over RPC unary + `POST /rpc/batch` | merged |
| #23 | Uniform `RpcErrorBody` with gRPC-style codes | merged |
| #24 | Streaming test coverage for `Sequence`-kind ops (no code change) | merged |
| #182 | Composable `RpcLink` chain on the generated TypeScript client + standalone `@cratestack/api` (`createBatchLink`, `createLoggerLink`) | merged |
| — | WS binding + `@@subscribe` directive + subscription runtime | pending — see above |

## Addendum: automatic client-side batching (#182)

The "Batching" motivation in this ADR's Context section (doing N writes in one round-trip) was scoped to the **server**: `POST /rpc/batch` accepting a hand-assembled sequence of frames. It didn't say anything about who assembles that sequence — every caller had to hand-build the `RpcRequest[]` array itself.

#182 closes that loop from the client side without changing this ADR's server-side design at all. The generated TypeScript RPC client gained a composable `RpcLink` chain (`CratestackRpcClientOptions.links`, modeled on tRPC's Links / Dio's interceptor chain), and a new standalone package, `@cratestack/api`, ships `createBatchLink()` — an `RpcLink` that transparently coalesces same-tick unary calls into one `POST /rpc/batch` request. The wire shape, per-frame error isolation, and no-in-batch-dependencies rules above are all unchanged; `createBatchLink` is purely a client-side scheduler sitting in front of the same batch endpoint. See the [RPC transport guide](../guides/rpc-transport#client-middleware-the-rpclink-chain) for the full design and usage.

This is TypeScript/RPC-transport only for now — the REST binding and gRPC-Web don't have an equivalent link chain, and Rust/Dart clients don't have one either.

## Amendment: the cbor-seq subscription binding

*(since 0.20.3, [cratestack#1001](https://github.com/cratestack/cratestack/issues/1001))*

Status: accepted for implementation on 2026-11-15. Nothing here is released. The text above stays as accepted; this section appends to it.

The decision above left subscriptions to their own design, which shipped as SSE, WebSocket and WebTransport (see [the subscriptions guide](../guides/subscriptions)). SSE is text, so it cannot carry binary frames without base64, and it cannot say that a stream ended cleanly. This amendment adds a binary binding over plain HTTP that has both properties. Signing a subscription stream builds on it, in [ADR 0006](./cose-envelope-adr#amendment-signed-subscription-open-with-unsigned-frames).

### The binding

- **Media type:** `application/cbor-seq` (RFC 8742).
- **Item:** one CBOR `ServerFrame`, byte for byte the frame the WebTransport stream carries (design doc `subscriptions-websocket.md` §6a.3). No new frame type is introduced.
- **Frame order:** `ready` first, then `next` for each event, ending with `err` or `end`. SSE has no explicit end, so a connection cut by a middlebox looks like a quiet stream. Here a clean close is always preceded by a terminal frame, so a stream that stops without one is detectably truncated.
- **Keep-alive:** a CBOR `null` every 15 seconds. It is not a `ServerFrame`, and readers skip it.
- **Open body:** CBOR. The RPC `POST` handler decodes the open by `Content-Type`.

### Negotiation

The binding is chosen by the request's `Accept` header and by nothing else.

| `Accept` | Binding |
|---|---|
| `application/cbor-seq` | cbor-seq |
| `text/event-stream` or `*/*` | SSE, unchanged, so existing clients see no difference |
| missing | `406`, as today |

### REST parity

REST gains `POST` subscribe routes, `POST <procedure path>` and `POST /<plural>/$subscribe`, so the binding is not RPC-only and a browser can send a body. Descriptors and contract rows are added with them.

### Bounds

- **Admission:** a per-principal and a per-connection cap, enforced where sessions are admitted.
- **Expiry:** the stream closes when the principal's credential expires.
- **Frame size:** every reader enforces a per-item size cap ([cratestack#1379](https://github.com/cratestack/cratestack/issues/1379)), as the WebTransport frame decoder already does.
- **Back-pressure:** a reader that lags behind its buffer is ended with an `unavailable` error frame. The server never buffers without bound for a slow client.

## Amendment: the cbor-seq batch upload

*(unreleased on main, [cratestack#1000](https://github.com/cratestack/cratestack/issues/1000), story [#1023](https://github.com/cratestack/cratestack/issues/1023))*

Status: accepted for implementation on 2026-12-10. Nothing here is released. The text above stays as accepted; this section appends to it.

`POST /rpc/batch` takes one array, so nothing runs until the whole array has arrived, and a client flushing an offline queue holds every mutation in memory to build it. This amendment adds a second request shape, a CBOR sequence, that the server reads and dispatches as it arrives. It is the unsigned half of the signed batch upload in [ADR 0006 §7](./cose-envelope-adr). The array shapes are untouched: a JSON or CBOR array body is read, limited and answered exactly as before.

### Request shape

- **Media type:** `Content-Type: application/cbor-seq` (RFC 8742). Parameters are ignored and the match is case-insensitive.
- **Item:** one CBOR `RpcRequest { id, op, input, idem? }`, the same frame the array carries. There is no outer array and no count; the body ends where the client stops.
- **Dispatch:** an item is dispatched when its last byte has arrived, in arrival order, one at a time, through the same per-frame function the array form uses. So the rules of [Strict batch, no in-batch dependencies](#strict-batch-no-in-batch-dependencies) hold unchanged: every frame is its own transaction, an `@isolation` frame retries on its own, a frame cannot refer to another.
- **Codec:** the router needs a CBOR codec. A router with only a JSON codec answers `415` before reading the body. Each frame is dispatched as a plain CBOR unary call; the response of a cbor-seq request is always cbor-seq, whatever `Accept` says.
- **Headers:** the `Idempotency-Key` header is refused with `400`, as on the array form. Idempotency stays a per-frame concern.

### Result correlation

The response is `application/cbor-seq`: one `RpcResponseFrame { id, output?, error? }` per request item, in request order, written as each frame completes. `id` is the request's, as in the array form, so an order-only client can zip and a keyed client can look up.

- **Partial failure** fails only its frame: a frame that cannot be dispatched (unknown op, an `input` that does not decode, a policy refusal) is answered with an `error` frame and the stream goes on.
- **A failure of the stream itself** ends the response with the in-band error item cbor-seq responses already use, `Tag(48900, RpcErrorBody)`. Frames answered before it stand. No frame after it was dispatched. The HTTP status is `200` once the first byte is written, so the terminal item is how a client tells a short, failed stream from a complete one; a response that stops without it, or inside an item, is truncated.
- **What ends a stream:** a body that is not well-formed CBOR, a body that stops inside an item, an item that is valid CBOR but not an `RpcRequest` (it has no `id`, so it cannot be answered as a frame), more than `BATCH_MAX_ITEMS` items, and a body past the size limit. The first three are `invalid_argument` with the messages `malformed cbor-seq batch body`, `cbor-seq batch body ends inside an item` and `batch item N is not an RpcRequest`; the last two are `invalid_argument` as well (`batch exceeds maximum of 1000 items`, `batch body exceeds the request size limit`).
- **Garbage after valid frames:** the valid frames are answered first, whatever the chunking, and then the stream ends with the error. A trailing byte is not silently ignored.
- **Before the first byte:** a refusal that happens before the body is read (the envelope is not authenticated, an `Idempotency-Key` header, no CBOR codec) is an ordinary error response with its own status and an `RpcErrorBody`, not a stream.

### Limits

The limits are enforced as bytes arrive, so a stream past a limit is cut off, not buffered.

- **Items:** at most `BATCH_MAX_ITEMS` (1000). The 1001st complete item is refused and not dispatched. This differs from the array form, which counts the whole array and refuses it before dispatching anything: a stream cannot be counted up front, so the first 1000 frames have already run.
- **Bytes:** the router's body limit (`body_limit_bytes`, `DEFAULT_BODY_LIMIT_BYTES` = 2 MiB by default) bounds the whole streamed body, counted as it arrives. A body past it ends the stream. The cut is at chunk granularity: frames wholly inside the chunks before the one that crosses the limit stand, and which those are depends on how the client's bytes were chunked. A deployment that flushes large queues passes a larger limit.
- **Depth:** an item may nest 256 levels in the boundary scanner and 128 when it is decoded, the limits every other CBOR body already has.
- **Memory:** the server holds the chunk it is reading and the item it is completing, and one frame's answer. The scanner rescans a pending partial item for each chunk, so an item arriving in tiny chunks costs more than the same bytes in a few large ones. The byte limit bounds that cost.

### Authentication, idempotency, rate limiting

- **Authentication:** the envelope is authenticated once, before the first byte of the body is read, against the method, path and headers and an **empty body**, as a subscription `GET` is. Every frame then shares that one verdict, as in the array form. An `AuthProvider` whose verdict is bound to the body hash cannot verify a streamed upload and refuses it at this point; signing the upload is [ADR 0006 §7](./cose-envelope-adr), out of scope here.
- **Idempotency:** the same per-frame function, so the same behaviour. Note that the server reads a frame's `idem` into `RpcRequest` but does not act on it in either form today; a `Idempotency-Key` header is the only idempotency input a dispatch consumes, and `/rpc/batch` refuses it. Closing that is a separate piece of work and applies to both forms.
- **Rate limiting:** `RateLimitLayer` counts the HTTP request, and `/rpc/batch` is always throttled wholesale (see `ratelimit/rpc_ops_filter.rs`). A cbor-seq batch is one request, as an array batch is. There is no per-frame hook in either form.
- **Other layers in front:** the compact-keys layer rewrites only compact payload types, so a plain cbor-seq upload passes it unchanged. The envelope layer reads a `/rpc/batch` body as one unary message; a streamed upload through it is the ADR 0006 §7 work.

### Clients

The Rust, TypeScript and Dart generated clients send it: `RpcClient::batch_cbor_seq` (all frames, collected) and `batch_cbor_seq_streaming` (each answer as it arrives), `batchSeq()` on the TypeScript runtime, and `batchSeq` on the Dart HTTP adapter. Each builds the body from the frames it is given and sends it as one request body; what is incremental is the server's reading and the answers the client yields. A client that wants to generate frames while the upload is in flight needs a streaming request body, which the client transports do not offer yet. The REST binding has no batch endpoint, so it has no counterpart.

### Rejected alternatives

- **A count-prefixed or length-prefixed envelope** (`[n, item, item, ...]`). Rejected: it recreates the array's problem, since the count is only known once the client has built every frame.
- **Answering the whole batch with an error status for a stream failure.** Rejected: a status cannot be changed after the first frame is written, and discarding answered frames would make the client re-send mutations that already ran.
- **A distinct `batch-seq` route.** Rejected: the shape is a `Content-Type` choice on the route that exists, as the cbor-seq subscription binding is an `Accept` choice, so routing, rate limiting and the envelope layer need no new path.

## Read Next

1. `../architecture/transport-architecture` for the codec / framing / envelope model that both bindings sit on top of.
2. `./core-architecture-adr` for the original v0 REST-only stance — its "RPC binding addendum" notes the supersession.
3. The local repo's `docs/design/rpc-transport.md` for the v1 design in the voice it was drafted — useful when implementing follow-ups like the WS binding, since the frame shapes and auth model are captured there in more detail than this ADR.
