---
title: Domain errors
description: Answer with an application's own error status and body instead of CrateStack's envelope. REST passes the body through byte for byte; RPC, batch frames, streams, subscriptions and MCP carry it in a `domainError` member; the Rust, TypeScript and Dart clients give it back typed. Unreleased.
---

# Domain errors

*(unreleased, [cratestack PR](https://github.com/cratestack/cratestack/pulls))* Everything on this page is on the
framework's `main` branch and not in a release yet. The design is
[ADR 0026: Domain Errors](/internals/domain-errors-adr).

Sometimes a service has to answer with an error the framework does not own. The status may be one that no
`CratestackError` variant names, such as 410, 413, 502 or 504. The body may be in a shape that the service's
clients already parse. The usual case is a gateway that proxies an upstream API. There the upstream's error
body is the contract, and the CrateStack envelope (`{code, message}`) around it breaks every client that
reads it.

`DomainError` is that error. It lives in `cratestack-core`, and every facade (`cratestack-pg`,
`cratestack-api`, `cratestack-sqlite`, `cratestack-client`) re-exports it as `cratestack::DomainError`.

- **REST** answers its status and its body byte for byte, with no envelope.
- **Every other transport** carries it in a `domainError` member of the error body it already has.
- **Every generated client** gives it back typed, with the body exactly as sent.

## Returning one

```rust
use cratestack::{CratestackError, DomainError};

fn window_closed() -> CratestackError {
    DomainError::json(
        410,
        "window_closed",
        r#"{"error":{"message":"Re-engagement window closed","code":131047}}"#,
    )
    .and_then(|error| error.with_header("Retry-After", "120"))
    .expect("a valid domain error")
    .into_error()
}
```

A procedure returns it like any other error: `Err(window_closed())`.

| Call | What it checks |
|---|---|
| `DomainError::new(status, code, content_type, body)` | `status` is 400 to 599. `code` is 1 to 128 characters of `A-Z a-z 0-9 _ . : -`. `content_type` is printable ASCII, has the shape `type/subtype` (parameters such as `; charset=utf-8` are allowed) and is at most 255 characters. `body` (anything `Into<Vec<u8>>`) is UTF-8 and at most `MAX_DOMAIN_ERROR_BODY_BYTES` (64 KiB). |
| `DomainError::json(status, code, body)` | The same, with the content type `application/json`. |
| `.with_header(name, value)` | Adds a response header, such as `Retry-After`. It refuses the framing headers (`Content-Type`, `Content-Length`, `Transfer-Encoding`), the hop-by-hop ones (`Connection`, `Keep-Alive`, `Upgrade`, `TE`, `Trailer`, `Proxy-Connection`) and `cratestack-domain-error`. It also refuses an invalid header name and a value with characters other than printable ASCII and tab. Names are stored lower-cased, in the order you add them. |
| `.into_error()` | The `CratestackError::Domain` to return. |

There is no `From<DomainError> for CratestackError`. The conversion is explicit, as it is for `AuthRefusal`.

### The validation errors

Every check returns a `DomainErrorInvalid`. Nothing is truncated or replaced without telling you. The enum is
`#[non_exhaustive]`, so a `match` on it needs a `_` arm.

| Variant | When |
|---|---|
| `Status(u16)` | The status is not 400 to 599. |
| `Code` | The code is empty, longer than 128 characters, or has a character outside `A-Z a-z 0-9 _ . : -`. |
| `ContentType` | The content type is not printable ASCII, has no `type/subtype`, or is longer than 255 characters. |
| `BodyTooLarge { limit }` | The body is larger than `MAX_DOMAIN_ERROR_BODY_BYTES`. |
| `BodyNotUtf8` | The body is not UTF-8. |
| `Header(String)` | The header is reserved, or its name or value is not valid. The string is the name you passed. |

These errors come from your own code at the point you build the answer. A client never sees them.

### Reading it back on the server

`DomainError` has `status()` (an `http::StatusCode`), `code()`, `content_type()`, `body()` (a `&str`),
`body_bytes()` and `headers()`. `CratestackError::domain_error()` returns the `DomainError` an error is, if it
is one. The `CratestackError` methods answer:

| Method | Answer |
|---|---|
| `status_code()` | The domain error's status. |
| `code()` | `"DOMAIN_ERROR"`. The application's code is `DomainError::code()`. |
| `public_message()` | The status's reason phrase (`"Gone"`), never the body. A status with no standard reason phrase gives `"error"`. |
| `detail()` | The application's code only. |
| `with_details(..)` | Ignored, and the error is returned unchanged. The body is the details. |

The RPC code comes from `cratestack::rpc::rpc_code(&error)`, which for a domain error is
`rpc_code_for_status(status)`. See [The RPC code](#the-rpc-code).

## On the wire

| Transport | What is sent |
|---|---|
| REST | The domain error's status, its `Content-Type` and its body, byte for byte, plus its extra headers and `cratestack-domain-error: <code>`. There is no envelope and no content negotiation: the body has one encoding, whatever the request's `Accept` says. |
| REST `@stream` procedure (`application/cbor-seq`) | If it fails before the stream starts, the REST answer above. Once the stream has started, the final error item, an `RpcErrorBody` with the `domainError` member. |
| RPC unary | The domain error's status and extra headers. The body is the `RpcErrorBody` in the negotiated codec, with `code` derived from the status, `message` the reason phrase, and the `domainError` member. There is no `cratestack-domain-error` header. |
| RPC batch frame | The frame's `RpcErrorBody`, with the same member. No headers. |
| Subscriptions and RPC streams (SSE, cbor-seq, WebSocket, WebTransport) | The terminal error frame, an `RpcErrorBody` with the same member. No headers. |
| A subscription that is refused before it opens | An `RpcErrorBody` in JSON, with the domain error's status and the same member. No extra headers, and no `cratestack-domain-error` header (see the warning below). |
| MCP | An `isError` result whose text is the CrateStack envelope, with the same member. |
| A domain error answered by a CrateStack middleware layer | On a REST path, the raw REST answer. On an `/rpc/*` path, the `RpcErrorBody` with the member, and the extra headers. |

### The `domainError` member

```json
{
  "code": "not_found",
  "message": "Gone",
  "domainError": {
    "status": 410,
    "code": "window_closed",
    "contentType": "application/json",
    "body": "{\"error\":{\"message\":\"Re-engagement window closed\",\"code\":131047}}"
  }
}
```

The member is the same in JSON and CBOR. `body` is one string, the exact text the application gave, and it
is never parsed or re-serialised. The extra headers are not part of the member. The constants are
`DOMAIN_ERROR_MEMBER` (`"domainError"`) and `DOMAIN_ERROR_HEADER` (`"cratestack-domain-error"`).

A client that reads the member checks it the way the server builds it. A member with a status outside 400 to
599 or a field of the wrong type is ignored, and the error reads as the ordinary error it rides on. The Rust
client also applies the code, content-type and size checks of `DomainError::new`.

### The RPC code

An RPC body still needs a `code` from CrateStack's vocabulary, so that a client that does not read the
member still handles the error sensibly. `rpc_code_for_status` derives it:

| Status | RPC code |
|---|---|
| 401 | `unauthenticated` |
| 403 | `permission_denied` |
| 404, 410 | `not_found` |
| 409 | `conflict` |
| 412, 428 | `failed_precondition` |
| 429 | `resource_exhausted` |
| 503, 504 | `unavailable` |
| any other 4xx | `invalid_argument` |
| anything else (500, 502, …) | `internal` |

The application's own code is in `domainError.code`. An application cannot set the top-level `code`.

### CORS

`cratestack-domain-error` is not a CORS-safelisted response header. A browser lets a cross-origin page read
it only when the server sends `Access-Control-Expose-Headers: Cratestack-Domain-Error`. Without it, the
TypeScript client in a browser reads a REST domain error as an ordinary `CratestackHttpError`, with the same
status and the application's body as its payload, but without `domain`. Same-origin pages and native Rust and Dart
clients need nothing.

::: warning A refused subscription is not answered raw
The `cratestack-domain-error` header and the raw body apply to REST procedure answers. A subscription whose
open fails with a domain error, on either binding, is answered with an `RpcErrorBody` in JSON that carries the
`domainError` member, and its extra headers are dropped. The TypeScript and Dart clients read the member on a
refusal. The Rust client reads it when it decodes the refusal as an envelope. No framework test covers this
path yet. The framework's own `docs/domain-errors.md` says this case gets the raw REST answer, but the code
(`encode_subscribe_error`) does not do that.
:::

## In the clients

The client never parses the body. It belongs to the application, which reads it by its content type.

### Rust

| Where | What you get |
|---|---|
| REST (`ClientError`) | `ClientError::Domain(DomainError)`. The client reads the `cratestack-domain-error` header first. If there is none, or the answer does not pass `DomainError::new`'s checks, it reads the envelope's `domainError` member. Without a `Content-Type`, the content type is `application/octet-stream`. |
| RPC unary and batch frames (`RpcClientError`) | `RpcClientError::Domain(DomainError)`, from the `domainError` member. A batch frame no longer becomes a `Remote` error with a status made up from its code. |
| Subscription `err` frames | `ClientError::Domain`. `RpcClientError::from(ClientError::Domain(_))` is `RpcClientError::Domain(_)`. |
| FFI (`RuntimeErrorWire`) | `code: Remote`, with `http_status`, `remote_code` (the application's code) and `remote_body` (the body's exact bytes). |

`domain_error()` on both `ClientError` and `RpcClientError` returns `Option<&DomainError>`.

```rust
match client.procedures().send(&args).await {
    Err(error) => {
        if let Some(domain) = error.domain_error() {
            // domain.status(), domain.code(), domain.content_type(), domain.body()
        }
    }
    Ok(reply) => { /* … */ }
}
```

Both enums are `#[non_exhaustive]`, so the new `Domain` variant is additive.

### TypeScript

```ts
export interface CratestackDomainError {
  readonly status: number;
  readonly code: string;
  readonly contentType: string;
  readonly body: string;
}
```

| Where | What you get |
|---|---|
| REST runtime | `CratestackHttpError.domain`: from the raw body of an answer marked with `cratestack-domain-error`, else from an envelope's `domainError` member. `domainErrorOf(error)` reads a `CratestackHttpError` only. |
| RPC runtime | `CratestackRpcError.domain` and `CratestackRpcStreamError.domain`. `domainErrorOf(error)` reads both, and also a batch frame's plain `error` body. |
| Subscriptions | `CratestackSubscriptionError.domain`, on a refusal and on a terminal `err` frame. `domainErrorOf` does not read this class: use `.domain`. |

`domain` is `undefined` for any other error. Both runtimes export `DOMAIN_ERROR_HEADER`.

```ts
try {
  await client.procedures.send({ kind: "x" });
} catch (error) {
  const domain = domainErrorOf(error);
  if (domain?.contentType === "application/json") {
    const upstream = JSON.parse(domain.body);
  }
}
```

### Dart

`CratestackDomainError` has `status`, `code`, `contentType` and `body`. Its `toString()` shows the status
and the code, never the body.

| Where | What you get |
|---|---|
| REST | `CratestackRestException.domainError`: from `rawBody` when the answer is marked with `cratestack-domain-error`, else from an envelope's `domainError` member. `rawBody` (`List<int>?`) holds the body's bytes as received. A marked body that is not UTF-8 is not a domain error. `toString()` shows `domainError=<code>` in place of the body. |
| RPC | `CratestackRpcException.domainError` and `RpcErrorBody.domainError`, unary, in a batch frame and for a stream's final error. |
| Subscriptions | `CratestackSubscriptionException.domainError`, on a refusal and on a terminal `err` frame. The new `CratestackSubscriptionException.fromBody(body, {status, message})` factory builds the exception from an error body. |

`domainError` is `null` for any other error, and reading it never throws. The constant
`cratestackDomainErrorHeader` is the header name.

A related change: a socket `err` frame whose `code` is not a string now reads as `unknown`, where it used to
throw a `TypeError`. SSE and cbor-seq already behaved this way.

## Idempotency, logs and traces

- **Replayed.** A domain error is a deliberate answer, so [`IdempotencyLayer`](./idempotency) records it
  like any other 4xx or 5xx. A retry with the same `Idempotency-Key` gets the same status, headers and body,
  byte for byte, and the handler does not run again. See [Replay fidelity](./idempotency#replay-fidelity).
- **Never logged.** `Display` is `"<status> <code>"` (`CratestackError`'s is `domain error <status> <code>`).
  `Debug` shows the status, the code, the content type, the body's length and the names of the extra
  headers. Neither shows the body or a header value. Where the framework logs an error's `detail()` (the
  audit log, the idempotency and envelope layers), a domain error gives its code. The Rust client errors and
  the Dart exceptions follow the same rule. The body can carry what a log should not, such as an upstream's error text or an
  identifier. Log it yourself if you need it.
- **Not forgeable by a refusal.** `AuthRefusal::with_member` ignores the name `domainError`, so an
  authentication refusal cannot pass for a domain error.

## Limits

- The body is UTF-8 text of at most 64 KiB. JSON, `application/problem+json`, plain text, XML and form
  bodies all qualify. A binary error body is out of scope. One string reaches the JSON and CBOR transports
  unchanged, where raw bytes would need base64 in a JSON frame.
- Extra headers ride on REST answers and RPC unary answers only. A batch frame, a stream's final item and a
  subscription refusal have no headers of their own.
- The Rust client's `@stream` pump does not decode the terminal error item (CBOR tag 48900) for any error.
  There a domain error, like any other error, arrives as a codec error. The TypeScript and Dart clients read
  it.
- The REST `cratestack-domain-error` header needs the CORS expose header for a cross-origin browser, as
  described in [CORS](#cors).

## Read Next

1. [ADR 0026: Domain Errors](/internals/domain-errors-adr): why the body passes through and why it is text.
2. [RPC transport](./rpc-transport#errors-uniform-rpcerrorbody-shape): the `RpcErrorBody` the member rides on.
3. [Idempotency](./idempotency): how a recorded answer is replayed.
4. [Auth provider](./auth-provider#reading-a-refusal-in-a-generated-client): the other error with members of
   its own, and how each client reads it.
5. [Subscriptions](./subscriptions): the terminal error frame on each binding.
