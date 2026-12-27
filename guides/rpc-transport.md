---
title: RPC transport
description: Pick `transport rpc` in your `.cstack` schema to swap REST routes for `POST /rpc/{op_id}` + `POST /rpc/batch`. Unary, batch, streaming and subscriptions work today, along with a composable `RpcLink` client middleware chain and `@cratestack/api`'s automatic batch-coalescing link.
---

# RPC transport

A `.cstack` schema's `TransportStyle` has two variants — REST and RPC. The default is REST — per-model `/users`, `/users/{id}`, `/$procs/<name>` routes, the shape this framework was built around. This guide covers the second style, **RPC** — a single `POST /rpc/{op_id}` route per callable, a `POST /rpc/batch` endpoint that takes N frames at a time, and content-negotiated streaming on the same unary route. One binding per schema; the macro emits exactly one binding's worth of routes and client surface. There is no runtime flip and no schema runs both.

::: info
There used to be a third variant. **Protobuf/gRPC support was removed in
0.8.5** ([ADR 0017](https://github.com/cratestack/cratestack/blob/main/docs/adr/0017-remove-grpc-protobuf.md));
`transport grpc` and the `@pb` attribute no longer parse at all. A schema
still declaring it gets a compile error pointing here:

```text
`transport grpc` is no longer supported: protobuf/gRPC support was removed in 0.8.5
(see docs/adr/0017-remove-grpc-protobuf.md). Migrate the schema to `transport rest`
or `transport rpc` and regenerate its clients
```
:::

This guide covers what the RPC binding does today and when to pick it. The full design is in [ADR 0005](../internals/rpc-transport-adr).

## Pick the binding

Declare the directive at the top of your `.cstack` file:

```cstack
transport rpc

datasource db {
  provider = "postgresql"
  url = env("DATABASE_URL")
}

auth Operator {
  id Int
}

model Widget {
  id Int @id
  name String

  @@allow("read", auth() != null)
  @@allow("create", auth() != null)
  @@allow("update", auth() != null)
  @@allow("delete", auth() != null)
}

procedure ping(args: PingArgs): PingArgs
  @allow(auth() != null)
```

Omit the directive for REST behavior unchanged. Defaults preserve everything written before the directive existed.

## Mounting the router

`include_server_schema!` emits an `rpc_router(...)` builder when `transport rpc` is set, same shape as the existing `model_router` / `procedure_router`:

```rust
use cratestack::axum::Router;

let app: Router = cratestack_schema::axum::rpc_router(
    db,
    MyProcedures,
    CodecSet::new(CborCodec, JsonCodec),
    MyAuthProvider,
);
```

The router mounts two paths:

- `POST /rpc/{op_id}` — unary for every CRUD verb + every procedure
- `POST /rpc/batch` — sequence of `RpcRequest` frames

::: warning
  **A JSON-only `CodecSet` will reject a default-generated TypeScript RPC client.** Since issue
  [#746](https://github.com/cratestack/cratestack/issues/746), `cratestack generate-typescript`
  defaults `transport rpc` clients to the native `@cratestack/cbor` codec, sending
  `Content-Type: application/cbor` and `Accept: application/cbor`. If your router is mounted with
  `CodecSet::new(JsonCodec)` alone — no `CborCodec` — those requests get `406`/`415` instead of a
  response. Mount `CodecSet::new(CborCodec, JsonCodec)` as shown above, or construct the client
  with `codec: jsonRpcCodec` if the server genuinely stays JSON-only (`--no-native-cbor` is removed
  *(Since 0.18.0, [cratestack#1281](https://github.com/cratestack/cratestack/pull/1281))*). See [TypeScript client
  generation](/guides/typescript-client-generation#the-cbor-codec) for the client side of this.
:::

## Op identity

Every callable in a `transport rpc` schema gets a stable dotted id. The id is the only dispatch key and appears in the URL:

| Schema construct | Op id | Kind |
|---|---|---|
| `model Widget` | `model.Widget.list` | `Unary` |
| `model Widget` | `model.Widget.get` | `Unary` |
| `model Widget` | `model.Widget.create` | `Unary` |
| `model Widget` | `model.Widget.update` | `Unary` |
| `model Widget` | `model.Widget.delete` | `Unary` |
| `procedure ping(...)` | `procedure.ping` | `Unary` |
| `procedure manyPings(...): PingArgs[]` | `procedure.manyPings` | `Sequence` |

The op id appearing in the URL (not the body) is deliberate — it lets nginx, CDNs, and HTTP tracing tools route and instrument per-op without parsing payloads.

On `transport rpc` the **canonical signed request is the actual rpc request** — not the REST shape. It is method `POST`, path `/rpc/<op_id>` (the concrete URL, e.g. `/rpc/model.Widget.update`, `/rpc/procedure.ping`), no query, and the raw rpc frame bytes as the body. Because the frame body carries the id / patch / args, signing it binds them — `model.Widget.get` for two different ids is two different signed requests. The server feeds exactly this into signature verification (`request_context`) and the `cratestack_route` tracing field, so it matches the rpc client byte-for-byte; the REST `/$procs/<name>` and `/<plural>[/<id>]` paths never appear on the RPC binding, for url, dispatch, signing, or logs. (On the REST binding the canonical stays the REST method / path / query / body.)

## Unary

Body shape per verb:

```jsonc
// POST /rpc/model.Widget.create
// body = CreateWidgetInput directly (same as the REST POST body shape)
{ "name": "left handle" }

// POST /rpc/model.Widget.get  or  /rpc/model.Widget.delete
{ "id": 42 }

// get (not delete) also accepts the REST fetch-query surface, all optional —
// same keys and semantics as GET /<plural>/{id}; old bare {id} frames
// keep working unchanged
{
  "id": 42,
  "fields": ["id", "name"],
  "include": ["parts"],
  "include_fields": { "parts": ["id"] },
  "computedParams": "{\"proxyUrl\":{\"width\":800}}"
}

// POST /rpc/model.Widget.update
// patch decoded against the model's UpdateWidgetInput shape
{ "id": 42, "patch": { "name": "new name" } }

// POST /rpc/model.Widget.list
// mirrors the REST URL query 1:1 — same keys, same semantics
{
  "limit": 20,
  "offset": 40,
  "cursor": "",  // @@paged models only, since 0.19.4; exclusive with offset
  "fields": ["id", "name"],
  "include": ["..."],
  "sort": "name desc",
  "where": "...",
  "filters": [{ "key": "active", "value": "true" }]
}

// POST /rpc/procedure.ping
// body = procedure Args directly
{ "args": { "nonce": "abc" } }
```

Response on success: the codec-encoded output directly (no envelope wrapper). Auth, codec negotiation, content-type rules — same as the REST binding.

Because `model.<M>.list` re-enters the REST list parser, the REST rules on filter and sort keys apply unchanged to `filters`, `where`, `or` and `sort`. Since 0.13.0 a key naming a `@server_only` field is refused like an undeclared field ([Field attributes](../reference/field-attributes#exposure-controls)), and a relation path applies the related model's read policy and `@@soft_delete` filter ([Relation filters and sorts](../reference/auth-support-matrix#relation-filters-and-sorts)).

## Batch — `POST /rpc/batch`

Send N requests in one round-trip, get N responses back **in the same order**:

```jsonc
// request body — a sequence of RpcRequest frames
[
  { "id": 1, "op": "procedure.ping",       "input": { "args": { "nonce": "a" } } },
  { "id": 2, "op": "model.Widget.create",  "input": { "name": "frame two" }, "idem": "client-key-7b3" },
  { "id": 3, "op": "model.Widget.get",     "input": { "id": 42 } }
]
```

```jsonc
// response body — a sequence of RpcResponseFrame, same order as the request
[
  { "id": 1, "output": { "nonce": "a" } },
  { "id": 2, "output": { "id": 17, "name": "frame two" } },
  { "id": 3, "error":  { "code": "not_found", "message": "widget 42" } }
]
```

Three deliberate behaviors:

1. **Per-frame errors don't poison the batch.** The envelope returns `200 OK` as long as the batch parsed; each frame's success or failure is on its own response frame.
2. **No transactional mode, no in-batch dependencies.** Each frame runs in its own transaction. A batch like `[create A, update B referencing A.id]` is not supported — use two roundtrips or a single `@procedure` that owns the composite operation.
3. **Per-frame idempotency only.** Send `idem` on each `RpcRequest`. The `Idempotency-Key` HTTP header is rejected on `/rpc/batch` as ambiguous.

*(Since 0.14.1.)* A frame that calls an [`@isolation`](./transaction-isolation#procedure-level-isolation) procedure runs that procedure in its own transaction at the declared level, with its own retries; the batch as a whole is still not atomic. A frame whose retries run out answers `aborted`.

*(Since 0.19.6, [cratestack#1352](https://github.com/cratestack/cratestack/issues/1352).)* Binary types ride the frames in the batch codec's own form. Over CBOR a `Uuid` is a 16-byte string and `Bytes` a byte string inside `input` and `output`, exactly as on a unary call, so a batch from the generated Rust client or from the TypeScript client (which writes a `Uint8Array` as a native CBOR byte string) works. Before this a CBOR batch carrying either was refused with `400` for the whole batch, or failed one frame with `invalid_argument`. The wire shape is unchanged: JSON bodies are byte-for-byte what they were, and the TypeScript and Dart clients need no regeneration. In Rust, a frame's `input` and `output` are now `RpcFrameValue` (a `serde_json::Value` plus a byte-string arm); build one with `serde_json::json!(..).into()` or `RpcFrameValue::encode_with(&codec, &value)`, and read one with `serde_json::Value::from(..)` or `.decode_with(&codec)`. Limits that remain: map keys must be strings, and CBOR tags other than bignums are refused. Subscription frames carry the same type, with the same rule: see [Subscriptions](./subscriptions#the-bindings) ([cratestack#1360](https://github.com/cratestack/cratestack/issues/1360)).

A `Uuid` may be CBOR text or 16 bytes in a unary body's `{ id }` and `input` and in a batch frame's `input` *(since 0.19.6, [cratestack#1359](https://github.com/cratestack/cratestack/issues/1359))*; responses still carry 16 bytes.

A malformed batch envelope (body that isn't a sequence of frames) returns `400`.

### A streamed batch (`application/cbor-seq`)

*(Unreleased on main, [cratestack#1000](https://github.com/cratestack/cratestack/issues/1000).)* Send `Content-Type: application/cbor-seq` with one CBOR `RpcRequest` per item instead of an array. The server dispatches each item as it arrives and answers with a cbor-seq of `RpcResponseFrame`s, one per request item in request order, each written as it completes. Use it to flush a large queue without building the whole array first. The array forms are unchanged.

- **Partial failure** fails only its frame (an `error` frame), as in the array form.
- **A failure of the stream** (a malformed or truncated body, an item that is not an `RpcRequest`, more than 1000 items, a body past the router's size limit) ends the response with the in-band `Tag(48900, RpcErrorBody)` item. Frames answered before it stand; none after it was dispatched. The status is `200` once the first byte is written.
- **Limits** are enforced as bytes arrive: 1000 items (the 1001st is refused, not dispatched, where the array form refuses the whole array before running anything) and the router's body limit on the whole stream (2 MiB by default; pass a larger `body_limit_bytes` for big queues).
- **Authentication** happens once, before the body is read, against an empty body: a provider that binds the body hash cannot verify a streamed upload.
- **Clients:** Rust `RpcClient::batch_cbor_seq` and `batch_cbor_seq_streaming`, TypeScript `runtime.batchSeq(requests)` (an `AsyncIterable`), Dart `adapter.batchSeq(requests)` (a `Stream`). They need the CBOR codec. The body is built from the frames you pass and sent as one request body; the answers are yielded as they arrive.

The wire contract is [ADR 0005's cbor-seq batch upload amendment](/internals/rpc-transport-adr#amendment-the-cbor-seq-batch-upload).

## Streaming — `Accept: application/cbor-seq`

List-return procedures (those declared as `... : T[]`) get `OpKind::Sequence` from the macro and negotiate over the **same** `POST /rpc/{op_id}` route as unary. Switch by content negotiation:

```http
POST /rpc/procedure.manyPings HTTP/1.1
Content-Type: application/cbor
Accept: application/cbor-seq
```

The response is a stream of codec-encoded chunks, terminated by end-of-body. With the default Accept the same op returns a single CBOR `Vec<T>` — the route doesn't change, only the wire shape.

Genuine incremental delivery is opt-in: only procedures explicitly marked with the `@stream` directive produce items as they're generated (via an `async_stream` generator internally). A plain `T[]`-returning procedure without `@stream` still negotiates `application/cbor-seq` correctly, but the response is fully buffered server-side first, then sent — it's a wire-shape change, not a latency win, unless the procedure opts in with `@stream`:

```cstack
procedure ticks(args: TickerArgs): Tick[]
  @allow(auth() != null)
  @stream
```

`@stream(resumable)` *(unreleased on main, after 0.24.0, [cratestack#1556](https://github.com/cratestack/cratestack/pull/1556))*
is the same stream plus a promise that the producer can restart from a cursor, so a **signed** stream can be resumed with
the `Cratestack-Resume` header. It changes nothing for an unsigned stream and no generated client signature. *(Unreleased on main (after 0.24.0), [cratestack#1563](https://github.com/cratestack/cratestack/pull/1563).)* Its
`ProcedureRegistry` method takes `resume: Option<ResumeFrom>` and the trait requires a `<name>_cursor(&Item)`, and the Rust
client resumes with `ResumeTracker` and `resuming(token)`; the TypeScript client resumes too (`resume` on `createSealedStreamLink`, *unreleased on main (after 0.24.0)*, [cratestack#1567](https://github.com/cratestack/cratestack/pull/1567)); Dart does not send the header yet. See
[Resuming a signed stream](./signed-transport#resuming-a-signed-stream) for what is built and what is not.

SSE (`text/event-stream`) is not implemented anywhere in the codebase today — it exists only as a forward-looking note in the RPC transport design doc, not as shipped behavior.

## Consuming streams

The wire side is one paragraph; the interesting question is what a client looks like on the other end of that pipe. CrateStack ships several client paths and you can pick per-app or per-request.

### The wire shape

`application/cbor-seq` is a sequence of self-delimiting CBOR top-level items concatenated back-to-back — no envelope, no length prefix, no framing bytes between items. The server emits it from `reqwest`/`axum`'s `bytes_stream()` so the body flushes as items are produced; the response is never fully buffered on the wire. The URL is the same `POST /rpc/{op_id}` that serves unary; only `Accept: application/cbor-seq` (the codec's `sequence_accept_header_value()`) flips the response shape. Op kind is decided by the schema (`OpKind::Sequence` for list-return procedures), not by the request — the model `list` verb is always `Unary` today, per the op id table [above](#op-identity).

### Path 1 — Rust client via `RpcClient::call_streaming`

The typed Rust path. The method returns a bounded `tokio::sync::mpsc::Receiver` so memory stays tight: 16 in-flight items max, with backpressure flowing back through reqwest's chunk stream when the consumer falls behind.

```rust
use cratestack::client_rust::rpc::{RpcClient, RpcClientError};

let mut rx = rpc_client
    .call_streaming::<TicksArgs, Tick>("procedure.ticks", &TicksArgs { count: 100 })
    .await?;

while let Some(item) = rx.recv().await {
    match item {
        Ok(tick) => render(tick),
        Err(RpcClientError::Remote(err)) => {
            // Per-item error — terminal. The next recv() will return None.
            eprintln!("server returned {}: {}", err.body.code, err.body.message);
            break;
        }
        Err(other) => {
            eprintln!("transport/decode error: {other}");
            break;
        }
    }
}
```

Two shape notes worth pinning down:

1. **Non-2xx responses surface before the channel opens.** `call_streaming` returns `Err(RpcClientError)` from its `await`, not as the first channel item. The channel exists only after the server has accepted the request and started streaming.
2. **Per-item errors are terminal.** Each `Err` in the channel is the last item; the pump task exits after sending it. Consumers don't need an inner loop guard — a single `while let Some(item) = rx.recv().await` covers happy path, transport mid-stream failure, and clean end-of-stream.

### Path 1b — Rust REST client via `<procedure>_streamed`

*(unreleased on main, [cratestack#1525](https://github.com/cratestack/cratestack/pull/1525), closes [#999](https://github.com/cratestack/cratestack/issues/999))*
The generated Rust REST client (`include_client_schema!` on a `transport rest` or implicit-transport schema)
gains a streamed call beside the buffered method of every list-returning procedure, a `@stream` one or a plain
`T[]`. For `procedure ticks(count: Int): Item[]` the client has both:

```rust
// buffered, as before: Result<Vec<Item>, ClientError>
let all = client.procedures().ticks(&args, &[]).await?;

// streamed: Result<ClientStream<Item>, ClientError>
let mut items = client.procedures().ticks_streamed(&args, &[]).await?;
while let Some(item) = items.recv().await {
    let item = item?; // an Err is terminal: the last item
    render(item);
}
```

- **Name and signature.** `<procedure>_streamed(&self, args, headers)`, where `<procedure>` is the snake-case
  method name. It calls the runtime's `CratestackClient::post_list_streamed`. `headers` is the same as on the
  buffered method.
- **Return type.** `ClientStream<O>`, exported from `cratestack-client-rust`, is an alias for
  `tokio::sync::mpsc::Receiver<Result<O, ClientError>>`: the REST twin of `RpcStream`, so generated code does not
  name tokio.
- **Open errors and item errors.** A call that cannot be made (nothing listening, say) is an `Err` from the
  `await`, not an empty stream. A failure after the stream has opened is a terminal `Err` item.
- **A `@stream` procedure** is streamed as `application/cbor-seq` from the server, so the first item arrives
  while the handler is still running.
- **A plain `T[]` procedure** is answered with a buffered body. The client reads it in full and replays it item
  by item through the same receiver: the same API, but no time-to-first-byte gain. Mark the procedure `@stream`
  to get one.
- **Computed-bearing items** (see [Computed fields](./computed-fields)) in a plain `T[]` list get the call too.
- **Not everywhere.** A unary procedure gets no `_streamed` sibling. `client::Procedures` and `FakeProcedures`
  keep only the plain calls. RPC is unchanged: `call_streaming` already streamed list procedures.
- **Name collision.** A procedure you name `<x>_streamed` next to `<x>` collides with the method generated for
  `<x>`, and nothing guards against it. Rename one of them.

### Path 1c — TypeScript REST client via `<procedure>Stream`

*(unreleased on main (after 0.24.0), [cratestack#1548](https://github.com/cratestack/cratestack/pull/1548), closes [#997](https://github.com/cratestack/cratestack/issues/997))*
The generated TypeScript REST client gains an `AsyncIterable` beside the buffered method of every
list-returning procedure (`T[]`, not `Page<T>`), a `@stream` one or a plain list:

```ts
for await (const item of client.procedures.ticksStream({ count: 100 })) {
  render(item);
}
```

- **Wire.** `Accept: application/cbor-seq`; each item is yielded as soon as its bytes arrive, so the first
  reaches you before the server has produced the last. Behind it is `CratestackRuntime.stream(method, path,
  options)`, which shares the boundary scanner with Path 4's `stream()`.
- **Errors.** A non-2xx answer is a `CratestackHttpError` from the first `next()`; the in-band `Tag(48900)`
  item is a `CratestackRestStreamError` thrown after the items already yielded; a dropped connection, a
  truncated item or malformed CBOR is a `CratestackRestTransportError`.
- **A plain `T[]` procedure** is answered buffered, which the client reads in full and replays item by item:
  the same API, no latency gain. Mark the procedure `@stream` to get one.
- **Needs `@cratestack/cbor`**, an optional peer, loaded on first use, because items are CBOR whatever the
  request's `codec`. See [TypeScript client generation](./typescript-client-generation#streaming-a-list-returning-procedure)
  for the presets and the name collision (`<x>Stream` beside `<x>`).
- **Not streamed:** model `list` routes. A signed stream is read in chain mode: add `createSealedStreamLink` to `streamLinks` *(unreleased on main (after 0.24.0), [cratestack#1559](https://github.com/cratestack/cratestack/pull/1559))*, see [Signed streams from TypeScript](./signed-transport#signed-streams-from-typescript).

### Path 1d — Dart REST client via `<procedure>Streamed`

*(unreleased on main (after 0.24.0), [cratestack#1544](https://github.com/cratestack/cratestack/pull/1544), refs [#998](https://github.com/cratestack/cratestack/issues/998))*
The generated Dart REST client gives every procedure that returns a plain list (`T[]`) a `<name>Streamed`
sibling that returns `Stream<T>`:

```dart
await for (final post in client.procedures.searchPostsStreamed(const SearchPostsArgs())) {
  render(post);
}
```

- **Wire.** `Accept: application/cbor-seq`; each item is yielded as its bytes arrive and the body is never
  buffered. The buffered `<name>` call is unchanged.
- **Errors.** A mid-stream `Tag(48900)` item ends the stream with a `CratestackRestException` (`code`,
  `message`, `details`, read as on any REST error), not a decode failure. A non-2xx answer throws the same
  exception before any item. A server that answers with one buffered array is read in full and replayed
  item by item. A body that stops in the middle of an item is a `FormatException`.
- **Shared decoder.** It reuses the RPC runtime's `CborSeqStreamTransformer` and pure-Dart
  `CratestackCborSeqScanner`; `CratestackHttpAdapter` takes the same optional `cborSeqDecoder:` hook as
  `CratestackRpcHttpAdapter`. See [Dart HTTP transport](/guides/dart-http-transport#streaming).
- **Not in this slice:** Riverpod stream providers, and model list routes (`GET /<model>`). The generated
  streaming surface (`CratestackHttpAdapter.executeStream`) appears only for a schema with a list-returning
  procedure.

### Path 2 — Flutter via callback + frb `StreamSink`

The reqwest-in-Rust path for Flutter apps. `FlutterRuntime::rpc_call_streamed` takes a callback that returns `bool` (false cancels); the natural wrap with `flutter_rust_bridge` is a `StreamSink<FlutterChunkWire>` so Dart code consumes a regular `Stream`. The full Rust shim lives in [`cratestack-client-flutter/README.md`](https://github.com/cratestack/cratestack/blob/main/crates/cratestack-client-flutter/README.md); the gist:

```rust
use cratestack_client_flutter::{FlutterChunkWire, FlutterHeader, FlutterRuntime, FlutterRuntimeError};
use flutter_rust_bridge::frb;

#[frb(sync)]
pub fn rpc_call_streamed(
    runtime: &FlutterRuntime,
    op_id: String,
    input: Vec<u8>,
    headers: Vec<FlutterHeader>,
    sink: flutter_rust_bridge::StreamSink<FlutterChunkWire>,
) -> Result<(), FlutterRuntimeError> {
    runtime.rpc_call_streamed(&op_id, input, headers, move |chunk| sink.add(chunk).is_ok())
}
```

On the Dart side one `switch` over `FlutterChunkWire` covers every termination path:

```dart
await for (final chunk in stream) {
  switch (chunk) {
    case FlutterChunkWire_Item(:final field0):
      final tick = Tick.fromWire(cbor.cbor.decode(field0));
      renderRow(tick);
    case FlutterChunkWire_End():
      break;
    case FlutterChunkWire_Error(:final field0):
      handleError(field0);
      break;
  }
}
```

`Item` carries one CBOR-encoded item's raw bytes — decode it on the Dart side with the `cbor` package (or anything else that speaks CBOR). `End` and `Error` are both terminal: no further variants follow either.

### Path 3 — Flutter via dio + `CborSeqStreamTransformer`

*(Since 0.16.0, [cratestack#1204](https://github.com/cratestack/cratestack/issues/1204).)* A generated client no longer needs the hand-wiring below: `CratestackRpcHttpAdapter.stream()` streams an `application/cbor-seq` answer through `CborSeqStreamTransformer` for you, over any `CratestackHttpTransport` (Dio's is `CratestackDioTransport`), with a pure-Dart `CratestackCborSeqScanner` by default and a `cborSeqDecoder:` argument to plug in `FlutterCborSeqDecoder`. A final `Tag(48900, RpcErrorBody)` item becomes a `CratestackRpcException`, and a call that gets no answer is a `CratestackTransportException`. See [Dart HTTP transport](/guides/dart-http-transport#streaming). The raw wiring below is for an app that drives Dio directly.

For apps that want HTTP to live in Dart — native NSURLSession/OkHttp visibility, dio interceptors for auth/retry/idempotency, Flutter DevTools network inspection, system proxy and certificate pinning — the generated Dart RPC runtime ships two primitives:

- `CborSeqDecoderHandle` — abstract interface; `Future<List<Uint8List>> feed(Uint8List)` plus `int pendingLen()`. The FFI-backed `FlutterCborSeqDecoder` (from `cratestack-client-flutter`) satisfies it; pure-Dart impls work for web or server-side Dart.
- `CborSeqStreamTransformer` — a plain `StreamTransformer<Uint8List, Uint8List>` that wraps any decoder handle. Composes with anything that produces `Stream<Uint8List>`.

```dart
final decoder = FlutterCborSeqDecoder();
final response = await dio.post<ResponseBody>(
  '/rpc/$opId',
  data: encodedInput,
  options: Options(
    responseType: ResponseType.stream,
    contentType: 'application/cbor',
    headers: {'Accept': 'application/cbor-seq'},
  ),
);

final items = response.data!.stream
    .transform(CborSeqStreamTransformer(decoder))
    .map((bytes) => Tick.fromWire(cbor.cbor.decode(bytes)));

await for (final tick in items) renderRow(tick);
```

Interceptors plug in at the dio level, not at the transformer level — the streaming path looks the same whether you've stacked auth, retry, and idempotency or not:

```dart
final dio = Dio(BaseOptions(baseUrl: baseUrl))
  ..interceptors.add(InterceptorsWrapper(onRequest: (opts, h) {
    opts.headers['Authorization'] = 'Bearer ${currentToken()}';
    opts.headers.putIfAbsent('Idempotency-Key', () => const Uuid().v4());
    h.next(opts);
  }))
  ..interceptors.add(RetryInterceptor(dio: dio, retries: 3)); // dio_smart_retry
```

Errors flow through Dart's normal stream error channel: decoder exceptions propagate as the underlying type; a stream that closes mid-frame raises a `FormatException`. Cancellation through `subscription.cancel()` propagates upstream into dio's request cancellation contract.

### Path 4 — TypeScript via `runtime.stream(...)` + `RpcStreamLink` chain

The browser/Node path, entirely in TypeScript — no Rust FFI in the loop at all. `cratestack generate-typescript` emits `CratestackRpcRuntime.stream()` for every RPC schema (both the `default` and `swr` output presets), backed by `fetch()`'s native streaming body reader and the same boundary-scan logic as the other three paths, reimplemented in TypeScript rather than shared through FFI.

```ts
import { ExampleWidgetClientClient, CratestackRpcStreamError } from "@example/widget-client";

const client = new ExampleWidgetClientClient("https://api.example.com", { basePath: "/api" });

try {
  for await (const tick of client.runtime.stream<Tick>("procedure.ticks", { count: 100 })) {
    renderRow(tick);
  }
} catch (error) {
  if (error instanceof CratestackRpcStreamError) {
    // Mid-stream sentinel (tag 48900) — the stream ends here either way.
    handleError(error.body);
  } else {
    // Transport failure: network error, malformed/truncated cbor-seq body.
    throw error;
  }
}
```

`stream()` negotiates `Accept: application/cbor-seq, <configured codec>` on every call. When the server picks the configured codec (the common case for a small/finite result), the body is a single encoded array, decoded and yielded in one go. When the server picks `application/cbor-seq` for a genuinely-incremental `@stream` procedure, a `CborSeqBoundaryScanner` reads the response body's `ReadableStream` chunk by chunk and yields each self-delimiting CBOR item as soon as its bytes are complete — never after buffering the whole response. A tag-48900 item ends the iteration by throwing `CratestackRpcStreamError` instead of yielding one more item; any other transport failure (a dropped connection, a truncated final item) throws `CratestackRpcTransportError` instead.

Unlike `call()`/`batch()`, `stream()` doesn't reuse the `RpcLink` chain — a `Response`-shaped link contract can't work for streaming (a link wanting to retry would need to clone an already-streaming body, defeating the point). Streaming links are shaped as async generators instead, via a separate `streamLinks` option:

```ts
// createLoggerStreamLink is generated alongside the runtime (src/links.ts)
// and re-exported from the package root, same as the runtime class itself.
import { ExampleWidgetClientClient, createLoggerStreamLink } from "@example/widget-client";

const client = new ExampleWidgetClientClient("https://api.example.com", {
  streamLinks: [createLoggerStreamLink()],
});
```

A stream link consumes the `AsyncIterable<RpcStreamFrame>` its `next` hands it and yields its own frames onward — `{ kind: "output", output }` for a decoded item, `{ kind: "error", error }` for the mid-stream sentinel — so a link author checks `frame.kind` rather than catching an exception. `links`/`streamLinks` are two separate chains on the same `CratestackRpcRuntime`; passing neither is a true no-op on both. See the [TypeScript client generation guide's "Composable links" section](/guides/typescript-client-generation#composable-links-cratestack) for the `@cratestack/*` package family that ships ready-made links (batching, logging) for the `links` chain — as of this writing that family doesn't yet ship a published `streamLinks` link, so a custom one (or the generated reference `createLoggerStreamLink`) is the starting point today.

### Pick one

| Path | Shape on the consumer side | When to pick |
|---|---|---|
| Rust `RpcClient::call_streaming` | `Receiver<Result<O, RpcClientError>>` | Rust server-to-server, Rust CLIs, anything where the consumer is Rust. Bounded mpsc gives backpressure for free. |
| Rust generated REST client `<procedure>_streamed` *(unreleased on main)* | `ClientStream<O>`, i.e. `Receiver<Result<O, ClientError>>` | Rust consumers of a REST-binding schema. Incremental only for a `@stream` procedure; a plain `T[]` is replayed from a buffered body. |
| TypeScript generated REST client `<procedure>Stream` *(unreleased on main (after 0.24.0))* | `AsyncIterable<O>` | Browser and Node consumers of a REST-binding schema. Needs the optional `@cratestack/cbor` peer; incremental only for a `@stream` procedure. |
| Dart generated REST client `<procedure>Streamed` *(unreleased on main (after 0.24.0))* | `Stream<O>` | Dart and Flutter consumers of a REST-binding schema, over any `CratestackHttpTransport`. Incremental only for a `@stream` procedure. |
| Flutter `FlutterRuntime::rpc_call_streamed` + frb `StreamSink` | `Stream<FlutterChunkWire>` in Dart | Flutter apps that are fine with one HTTP stack (reqwest in Rust); items decode Dart-side. |
| dio + `CborSeqStreamTransformer` + `FlutterCborSeqDecoder` | `Stream<Uint8List>` in Dart | Flutter apps that want native HTTP visibility, dio interceptors, or Flutter DevTools network inspection. HTTP lives in Dart; only frame-boundary detection lives in Rust. |
| TypeScript `runtime.stream(...)` + `streamLinks` | `AsyncIterable<O>` in TypeScript | Browser and Node consumers of a `transport rpc` schema — the generated web/Node client, no Rust or Dart toolchain involved. |

For a worked end-to-end Rust example see [`examples/rpc-streaming-client-rust`](https://github.com/cratestack/cratestack/tree/main/examples/rpc-streaming-client-rust). For the three-crate client split see [Client Runtime](../architecture/client-runtime); for the framing decisions see [ADR 0005 §3.3](../internals/rpc-transport-adr).

## Errors — uniform `RpcErrorBody` shape

Every error on the RPC binding — whether raised inside the dispatcher (decode failure, unknown op id) or inside a handler (auth denied, not found, validation failed) — wire-shapes as:

```jsonc
{
  "code": "not_found",
  "message": "widget 42",
  "details": null
}
```

The `code` field uses **gRPC-style lowercase strings**: `not_found`, `invalid_argument`, `permission_denied`, `failed_precondition`, `conflict`, `aborted` (since 0.14.1), `unauthenticated`, `resource_exhausted`, `unavailable`, `internal`. Never the REST binding's `SCREAMING_CASE` (`NOT_FOUND`, `FORBIDDEN`, …).

HTTP status codes match the error category. Clients that catch by status work unchanged from REST; clients that parse the body get a stable string vocabulary.

An `AuthProvider` refusal adds top-level members next to these three and may send `WWW-Authenticate` (see [Refusing a request](./auth-provider#refusing-a-request)); every generated client keeps them, typed *(since 0.17.1, [cratestack#1243](https://github.com/cratestack/cratestack/issues/1243))*: see [Reading a refusal in a generated client](./auth-provider#reading-a-refusal-in-a-generated-client). A step-up refusal (code `unauthenticated`, `error: "insufficient_user_authentication"`, unary or in a batch frame) is typed as `StepUpRequired` *(since 0.17.1, [cratestack#1244](https://github.com/cratestack/cratestack/issues/1244))*: see [A step-up refusal in a generated client](./auth-provider#a-step-up-refusal-in-a-generated-client).

A CBOR request body is exactly one item. Bytes after the first item are refused with `400`, as a JSON body with trailing characters already was: `invalid_argument` on `/rpc/{op_id}` and `/rpc/batch` (`CODEC_ERROR` on a REST route), with the public message `invalid request payload`. The operator-facing detail reads `failed to decode CBOR body: N bytes left unconsumed after the value`. Trailing bytes were silently ignored before *(Since 0.16.0, [cratestack#1153](https://github.com/cratestack/cratestack/issues/1153).)* Send one item per body, except on `/rpc/batch`, which also takes `Content-Type: application/cbor-seq` (one `RpcRequest` per item): see [A streamed batch](#a-streamed-batch-application-cbor-seq).

`resource_exhausted` (REST `TOO_MANY_REQUESTS`, HTTP 429) and `unavailable` (REST `UNAVAILABLE`, HTTP 503) arrived in 0.11.0 alongside the additive `CratestackError::TooManyRequests` variant ([#846](https://github.com/cratestack/cratestack/issues/846)). This matters most for `/rpc/batch`: that response is always HTTP 200 and the per-frame status is synthesized from the code, so before the arm existed a throttled frame surfaced as a synthetic 500. `@cratestack/link-batch`'s `errorStatus` now maps `resource_exhausted` to 429.

`aborted` (REST `TRANSACTION_ABORTED`, HTTP 409) is new in 0.14.1. It means an [`@isolation`](./transaction-isolation#retries-exhausted) procedure ran out of retries after serialization failures or deadlocks: nothing was committed, and sending the same request again (for a unary call, under the same `Idempotency-Key`, which `IdempotencyLayer` released) is expected to succeed. `conflict` keeps its meaning (a retry repeats it). Only that procedure answers `aborted`; a caller that propagates another procedure's abort answers `internal`. `@cratestack/link-batch`'s `errorStatus` maps `aborted` to 409, the Rust client does the same for a batch frame, and the TypeScript and Dart RPC runtimes list the code.

An application's own error (a `DomainError`) keeps this shape and adds a `domainError` member with its status, its own code, its content type and its body as sent; `code` is derived from the status and `message` is the reason phrase *(unreleased, [cratestack#1512](https://github.com/cratestack/cratestack/pull/1512))*. A unary answer also carries its status and extra headers. See [Domain errors](./domain-errors).

The two tower middleware layers participate in this vocabulary too: every response they emit themselves is now the codec-negotiated envelope — `RpcErrorBody` on `/rpc/*` paths, `CratestackErrorResponse` elsewhere — rather than a bare `text/plain` string. See [rate limiting](./rate-limiting#request-flow).

## Client middleware — the `RpcLink` chain

Before today, the generated TypeScript RPC client had exactly two extension points: a single `fetch` override and a single `headers` value. That's fine for one concern, but layering independent ones — logging, retry, auth-refresh — meant one consumer's override clobbering another's; there was no way to compose them.

`CratestackRpcClientOptions` now takes a `links?: RpcLink[]` array instead, modeled on [tRPC's Links](https://trpc.io/docs/client/links) and Dio's interceptor chain: each link wraps the next, terminating in the real network call. An empty or omitted `links` array is a true no-op — byte-identical to not having the option at all, so existing generated clients are unaffected until you opt in.

The types live in a new generated `src/links.ts`, re-exported from the client's `index.ts`:

```ts
export interface RpcLinkRequest {
  readonly kind: "unary" | "batch";
  readonly opId: string;
  readonly input: unknown;           // raw, pre-codec-encode
  readonly headers: Headers;
  readonly signal: AbortSignal | null;
  readonly idempotencyKey?: string;
  readonly codec: CratestackRpcCodec;
  readonly fetchFn: typeof fetch;
  readonly urls: { unary(opId: string): string; batch(): string };
}

export interface RpcLinkResponse { readonly response: Response; }

export type RpcLinkNext = (request: RpcLinkRequest) => Promise<RpcLinkResponse>;

export type RpcLink = (request: RpcLinkRequest, next: RpcLinkNext) => Promise<RpcLinkResponse>;

// Reference link, ships in every generated project:
export function createLoggerLink(logger?: Pick<Console, "info" | "error">): RpcLink;
```

Wire one or more links in at construction time:

```ts
import { ExampleWidgetClientClient } from "@example/widget-client";
import { createLoggerLink } from "@example/widget-client";

const client = new ExampleWidgetClientClient("https://api.example.com", {
  links: [createLoggerLink()],
});
```

Two composition rules to keep straight:

1. **`next` re-runs everything below it in the chain** — the real fetch *and* any links declared after it — never "just" the terminal fetch. That's what lets a retry link compose with an auth-refresh link declared earlier: calling `next` from the retry link re-invokes the auth-refresh link's own `next` chain on each attempt, not a shortcut straight to the network.
2. **`stream()` calls bypass the chain entirely.** A link that wants to inspect a response body would need to clone/replay a streamed body, which defeats the point of streaming — so `call()` and `batch()` go through `links`, `stream()` doesn't. If you need logging or auth-refresh on streaming calls today, wrap the call site itself rather than relying on a link. (Sealing is a stream link, `createSealedStreamLink`, not a link of this chain.)

This is **RPC-transport (`transport rpc`) only.** The REST binding (`transport rest`) doesn't have a link chain yet — that's a future ticket, not an oversight.

### Automatic call coalescing with `@cratestack/api`

[`@cratestack/api`](https://github.com/cratestack/cratestack/tree/main/packages/cratestack-api) is a new, hand-written (not generated) npm package, published standalone with provenance, inspired by [batshit](https://github.com/yornaath/batshit). It ships `createBatchLink()` — a batshit/tRPC-`httpBatchLink`/Apollo-`BatchHttpLink`-style automatic batch scheduler, implemented as an `RpcLink` so it composes with `createLoggerLink()` or any other link instead of being a `fetch` override that would clobber them. It transparently collapses multiple unary RPC calls issued within the same tick into one `POST /rpc/batch` request — the same batch envelope described [above](#batch-post-rpc-batch), just assembled for you instead of hand-built.

```ts
import { createBatchLink, createLoggerLink } from "@cratestack/api";
import { CratestackRpcRuntime } from "./generated/runtime";

const runtime = new CratestackRpcRuntime("https://api.example.com", {
  links: [createLoggerLink(), createBatchLink()],
});
const client = new MyGeneratedClient(runtime);

// These three calls, issued in the same tick, become ONE /rpc/batch request:
const [a, b, c] = await Promise.all([
  client.widgets.get(1), client.widgets.get(2), client.widgets.get(3),
]);
```

Semantics worth knowing before you reach for it:

| Behavior | Detail |
|---|---|
| Batching window | A microtask by default — same-tick calls collapse. Widen it across ticks with the `windowMs` option. |
| Dedup | Only collapses calls that share an explicit `idempotencyKey`. Unmarked calls are never auto-collapsed, even if textually identical — blindly merging two unmarked mutations would be unsafe, and the server does no dedup of its own. |
| Aggregate headers | Queued calls are partitioned by full transport signature (headers, fetch impl, codec, URL) before flushing — calls that share a signature share one `/rpc/batch` request; calls with different headers land in **separate** `/rpc/batch` requests instead of silently losing their headers. A `maxBatchSize` option further caps how many entries land in one partition's request before it splits. |
| Abort | Cancelling an individual call only cancels it pre-flush. Once its batch has been sent, the call rides the in-flight batch to completion. |

**This is unrelated to the server-side ORM batch primitives in [Batches](./batches)** (`batch_get`/`batch_create`/`batch_update`/`batch_delete`/`batch_upsert`). Both are called "batch" and both end up as one round trip, but they solve different problems at different layers: `createBatchLink` is client-side RPC-call coalescing — turning N small HTTP requests the *caller* issued into one `/rpc/batch` request, transparently, with no change to caller code. The ORM batch primitives are a server-side API a handler calls deliberately, taking an array of rows and processing them with per-item success/failure. Don't conflate the two — a call through `createBatchLink` still dispatches to whatever the schema's routes do per op; it doesn't imply the handler on the other end is using `batch_create` internally.

## The transport line and its options

*(Unreleased.)* The `transport` line takes options after the style, in any order, each once:

```cstack
transport rpc packed cbor_only
```

- `cbor_only` (`rpc` only): JSON goes; CBOR stays.
- `packed` (`rpc` or `rest`): the service switches packed on. It stands in the main schema file
  only, like the rest of the line: an included file or a part cannot switch it on.

**With `packed`, every operation whose answer holds a list says `@share` or `@no_share`**
(`@@share` or `@@no_share` on a model): a procedure that returns `T[]`, a `@stream`, a
`Page<T>`, any answer with a list of structs inside, a model's `list`, and its `get` and
`subscribe` when a to-many relation can be included. Where a list stands is read from the wire shape of the answer (`cratestack contract shape`
prints it), a `@computed` field's included, and a list of plain values inside an answer does
not count. A model with a composite key has no packed shape yet and is answered in the other encodings
only; `check` asks it to answer all the same, and says why. `cratestack check` names every operation
that has not answered, in one run; there is no default and no list of exceptions. Without
`packed` nothing is asked. `@no_share` is the answer when you are not sure; `@share` where
every row belongs to the caller and nobody else can choose a value in them. See
[the attributes](../reference/field-attributes#share-and-share).

**What `packed` serves** *(since 0.26.0)*. The generated router serves one more media type,
`application/vnd.cratestack.packed`, beside everything it served before. A packed body holds values by
position, with no field names and no type marks; `Cratestack-Contract` names the shape that says which value
stands where. Handlers, policies, validators and idempotency run as before, and there is nothing to switch on
in code.

The generated Rust client asks for it with `with_packed`:

```rust
use cratestack::client_rust::CompactStart;

let client = cratestack_schema::client::Client::with_packed(runtime, CompactStart::Always);
```

- With `CompactStart::Always` the first request goes out packed already. A server that does not serve packed
  answers it with `415`, so release the servers first.
- A list that the client reads item by item arrives as one packed body, through the same method.
- **Not packed:** a `@stream`, a subscription, `/rpc/batch`, a sealed call, an error, and an operation without
  a wire shape. They use compact keys or named CBOR as before.
- The Dart and TypeScript generators accept the schema and write the same client as without the word.
- With a contract lock, run `cratestack contract lock` again after you add the word: the lock then keeps the
  shape of each operation too, and older packed clients go on working.

A refused packed request answers in CBOR: `400` for a missing or malformed `Cratestack-Contract` or body, `426` for a
shape the server does not know, `415` for an operation without a packed form, `406` when nothing in `Accept` can be
served, `413` for a body over the limit, and `422` for a value the contract does not allow.

## When to pick RPC

| You want | Pick |
|---|---|
| Cacheable GETs, per-route metrics, REST tooling ecosystem | `transport rest` |
| Multi-op batching in one round-trip | `transport rpc` |
| One uniform error vocabulary across every op | `transport rpc` |
| List/audit/feed streaming with a single content-type flip | Either — REST and RPC both serve `application/cbor-seq` on list-return shapes |
| Subscriptions / push channels | Either — see [Subscriptions](./subscriptions) |
| Server-to-server only, prefer one consistent op-id namespace | `transport rpc` |
| Public API that benefits from HTTP-native caching at a CDN | `transport rest` |

Schemas can't switch styles without migrating clients, so pick deliberately. If you're unsure, REST is the back-compat default.

## Subscriptions

`model.<X>.subscribe` and `subscription procedure` ops are served on `/rpc/subscribe/{op_id}` (SSE, or, with `Accept: application/cbor-seq`, a CBOR sequence of frames *(since 0.20.3, [cratestack#1001](https://github.com/cratestack/cratestack/issues/1001))*), and, with their extensions, over a WebSocket at `/rpc/ws` and over WebTransport. *(Since 0.18.0.)* See [Subscriptions](./subscriptions) for the delivery contract, the per-event read policy, the bindings and the clients.

A `subscription procedure` marked `@frames(unsigned)` *(since 0.20.4, [cratestack#1378](https://github.com/cratestack/cratestack/issues/1378))* may be opened with a [signed request](./signed-transport#signed-subscriptions-frames-unsigned) (`POST /rpc/subscribe/{op_id}` carries the sealed message); its frames are plain hints. The generated Rust, TypeScript and Dart clients open it signed *(since 0.20.4)*; see [From the generated clients](./signed-transport#from-the-generated-clients). *(Unreleased on main (after 0.24.0), [cratestack#1561](https://github.com/cratestack/cratestack/pull/1561).)* A signed open that asks for `Accept: application/vnd.cratestack.cose-seq+cbor-seq` gets chain-signed frames, marked or not; see [Signed subscriptions in chain mode](./signed-transport#signed-subscriptions-in-chain-mode). *(Unreleased on main (after 0.24.0), [cratestack#1562](https://github.com/cratestack/cratestack/pull/1562).)* The generated TypeScript client reads an unmarked subscription as that verified chain over RPC when its sealer has `chainFetchFor` (`createSealedSubscriptions` does); the Rust client does too, and Dart does not yet.

## Read Next

1. [ADR 0005: RPC Binding for `transport rpc` schemas](../internals/rpc-transport-adr) — the canonical design, including the design decisions made along the way (URL routing, dispatcher delegation, error wire shape) and the deferred items.
2. [Transport architecture](../architecture/transport-architecture) — the codec / framing / envelope model that both bindings sit on top of.
3. [Idempotency](./idempotency), [Batches](./batches) — closely related primitives that work the same way on either binding. Note that `Batches` covers the server-side ORM primitives, a different concept from the client-side `createBatchLink` covered above.
4. [TypeScript client generation](./typescript-client-generation) — where the generated `CratestackRpcRuntime` and its `links` option are constructed day-to-day.
