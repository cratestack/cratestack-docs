---
title: "ADR 0025: Host Wire Seams for the Rust Client"
description: A host plugs its own transport, signing and stream framing into a generated Rust client without forking CrateStack. The Rust client gets the HTTP transport seam the Dart client has had since 0.16.0, and include_client_schema! emits a procedures trait, its implementation and a fake. Proposed.
---

# ADR 0025: Host Wire Seams for the Rust Client

## Status

**Proposed**, 2026-12-05. Acceptance is the maintainer's decision. The number is the next free one across both
repositories: 0024 is taken. This ADR lives here because the seam is public API that client authors implement.

## Context

A generated Rust client (`include_client_schema!`) sends every call through `reqwest`. A host that sends calls
some other way cannot use it. Examples are a host that signs the final request bytes into an envelope of its own,
a host that speaks HTTP/3 or sends calls over a WebSocket, and a test that answers from memory. Such a host takes
the generated types and writes every call method by hand. This is the hand-written code a schema-first framework
exists to remove.

What CrateStack already has, at `cratestack/cratestack@4370809e` (0.22.0):

| Need | Exists | Where |
|---|---|---|
| Encode and decode a body | `CratestackCodec`, `HttpClientCodec` | `cratestack-core`, `cratestack-client-rust` |
| Seal or open a body with the request's context, unary and streamed | `CratestackEnvelope`, `StreamSealer`, `StreamOpener` | `cratestack-core::codec` (ADR 0006) |
| Add headers to a call | `RequestAuthorizer` | `cratestack-client-rust` |
| Streamed answers | `@stream` procedures as `application/cbor-seq`; subscriptions over SSE, WebSocket and WebTransport | server and every client |
| A transport port | Dart only: `CratestackHttpTransport`, since 0.16.0 | generated `runtime.dart` |

Three things are missing in Rust:

1. **A transport port.** `HttpClient` is a crate-private enum over `reqwest::Client` and
   `reqwest_middleware::ClientWithMiddleware`.
2. **A port over the generated calls.** `ProceduresClient<C>` is a struct, so an app that depends on it cannot swap
   in a fake.
3. **A body rewrite at the transport.** `CratestackEnvelope` binds a body to the op id or route template on
   purpose, never to the raw URL path. A host format that signs the final method, path and query has to see the
   request as it goes out.

## Decision

### 1. The Rust client gets the Dart transport seam

`cratestack-client-rust` adds a public module `transport`:

```rust
pub struct TransportRequest {
    pub method: http::Method,
    pub url: url::Url,             // absolute, query included
    pub headers: http::HeaderMap,  // everything the client set, after the authorizer and the envelope
    pub body: bytes::Bytes,        // the exact bytes; empty for no body
    pub idempotency: RequestIdempotency,
}

pub struct TransportResponse {
    pub status: http::StatusCode,
    pub headers: http::HeaderMap,
    pub body: BodyStream,          // read once, as it arrives
}

pub type BodyStream = Pin<Box<dyn Stream<Item = Result<Bytes, TransportError>> + Send>>; // no `Send` on wasm32

#[derive(Debug, thiserror::Error)]
#[error("{message}")]
pub struct TransportError { pub may_have_run: bool, pub message: Cow<'static, str> }

#[async_trait::async_trait]                    // `?Send` on wasm32, as `RequestAuthorizer`
pub trait HttpTransport: Send + Sync + 'static {
    async fn send(&self, request: TransportRequest) -> Result<TransportResponse, TransportError>;
}

impl<C: HttpClientCodec> CratestackClient<C> {
    pub fn with_transport(self, transport: Arc<dyn HttpTransport>) -> Self;
}
```

The contract is the Dart one:

- A transport resolves with the response for every status. The client maps a 4xx or 5xx as it does today.
- It fails with `TransportError` only when no answer came. `may_have_run` says whether the server can have seen
  the request.
- It may rewrite the body and the headers, and so seal the request in a format of its own. The client sets the
  inner `Content-Type`, and the transport may replace it with its own media type. A server, or a gateway in front
  of it, has to remove the wrapper again.

`reqwest` stays the default adapter. `HttpClient` gets a third variant, `Transport(Arc<dyn HttpTransport>)`, and
the plain and middleware paths do not change. Every send path uses it: buffered, streamed, sealed, RPC unary,
batch and `@stream`. The subscription transports (SSE, WebSocket, WebTransport) keep their own connections in
this version. Making `reqwest` an optional default feature is a later change. The port already lets a host avoid
it at run time.

Order on a call: `codec.encode`, then the authorizer's headers, then `envelope.seal` when one is set, then the
compact wire, then `transport.send`. An answer goes back in the reverse order. Retries belong to the transport,
because only the transport knows whether a call may have run.

### 2. `include_client_schema!` emits a trait, its implementation and a fake

For each schema the `client` module gains:

```rust
#[async_trait::async_trait]
pub trait Procedures: Send + Sync {
    async fn ping(&self, args: &procedures::ping::Args) -> Result<procedures::ping::Output, ProcedureError>;
    async fn ticks(&self, args: &procedures::ticks::Args) -> Result<RpcStream<Tick>, ProcedureError>; // @stream
}
impl<C: HttpClientCodec + Clone + Send + Sync + 'static> Procedures for ProceduresClient<C> { /* delegates */ }

#[derive(Default, Clone)]
pub struct FakeProcedures { /* one optional handler per procedure */ }
impl FakeProcedures {
    pub fn on_ping(self, f: impl Fn(&procedures::ping::Args) -> Result<procedures::ping::Output, ProcedureError> + Send + Sync + 'static) -> Self;
    pub fn on_ticks(self, f: impl Fn(&procedures::ticks::Args) -> Result<Vec<Tick>, ProcedureError> + Send + Sync + 'static) -> Self;
}
impl Procedures for FakeProcedures { /* a procedure with no handler is `ProcedureError::unimplemented` */ }
```

- `ProcedureError` is `RpcClientError` on `transport rpc` and `ClientError` on REST, which are the errors the
  methods return today.
- The trait can be used as `Arc<dyn Procedures>`, which is how an app injects a client. It costs one allocation per
  call. The inherent methods stay, so `.queue(&mut batch)` still works.
- The fake has no dependency and no I/O. A test builds it with `on_*` handlers, and a `@stream` handler returns a
  `Vec` that the fake replays through a channel.
- REST and RPC ship together. Model CRUD traits come later; this ADR covers procedures only.
- **Dart and TypeScript are exempt from the parity rule, by decision.** Their generated classes can already be
  replaced in a test: a Dart class through `implements`, a TypeScript object through its structural type. A
  generated fake for them would be new API with no gap to close.

### 3. Streams need no new framing

`@stream` already gives a typed, incremental `RpcStream` over `application/cbor-seq`. Through a custom transport
the cbor-seq reader takes `BodyStream` instead of `reqwest::Response::bytes_stream`. A host stream format of its
own (an SSE dialect, a tagged frame layout) is not part of this ADR. If one is needed, a later ADR adds a framing
trait beside `StreamSealer`.

### 4. The server half is the envelope

A service that verifies the host format itself implements `CratestackEnvelope` (and `StreamOpener` for streams),
which the axum envelope layer already calls. A service behind a gateway that verifies and removes the wrapper
needs nothing.

## Consequences

- A host plugs signing, HTTP/3, WebSocket-first calls, wasm or a fake under every generated Rust client, and stops
  writing call methods by hand.
- `cratestack-client-rust` gains a public trait it must keep stable, which the comment on `HttpClient` avoided on
  purpose. Mirroring the Dart contract keeps it small: one method, and plain `http` types.
- The `facade-disjointness` proof is unchanged: `http` and `url` are already in the client's graph through `reqwest`.
- A sealing transport sees the inner `Content-Type` and the final URL, so it can bind the method, the path and the
  query.

## Alternatives considered

- **A third `HttpClient` variant for one host's stack.** This ties the framework to a private type. Rejected.
- **A `reqwest_middleware::Middleware` that signs the body.** It works only on `reqwest`, so it cannot carry HTTP/3
  through another stack, a WebSocket or wasm. Rejected.
- **Generating the trait by a separate CLI step.** That would be one more generated file to keep in sync, while
  the macro already has the procedure list. Rejected.
