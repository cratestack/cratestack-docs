---
title: "ADR 0026: Domain Errors"
description: A host answers with its own error status and body. REST passes the body through with no envelope; every other transport carries it in a domainError member. The body is UTF-8 text of at most 64 KiB, the RPC code is derived from the status, and extra headers ride on REST and RPC unary only. Accepted; unreleased.
---

# ADR 0026: Domain Errors

## Status

**Accepted**, 2026-12-09. Decided under delegation by the maintainer. The number is the next free one: 0025 is
[Host Wire Seams for the Rust Client](/internals/host-wire-seams-adr).

Built in the framework *(unreleased, [cratestack PR](https://github.com/cratestack/cratestack/pulls))*. The
guide is [Domain errors](/guides/domain-errors).

## Context

Every error a CrateStack service answers is a `CratestackError`. REST encodes it as the envelope
`CratestackErrorResponse` (`code`, `message`, optional `details` and extra members) in the negotiated codec.
RPC encodes it as `RpcErrorBody`, with a gRPC-style code. The status comes from the variant.

A host could not answer with an error that CrateStack does not own:

1. **A status no variant names.** 410, 413, 502 and 504 have no variant.
2. **A body its clients already parse.** A gateway that proxies an upstream API has a contract: the upstream's
   error body. Inside the envelope, that body becomes a string or a `details` value, and every client that
   reads the upstream's shape breaks.
3. **Its own code.** 0.23.1 added `with_details`, where a host can put its own code (for example
   `json!({"code": "quota_exceeded"})`). That keeps the framework's top-level `code` and envelope, so it does
   not solve 1 or 2.

The answer has to reach every transport that can carry an error: REST, RPC unary, RPC batch frames, the
terminal error of a `@stream` procedure or a subscription (SSE, cbor-seq, WebSocket, WebTransport), and MCP.
The Rust, TypeScript and Dart clients have to read it on each one.

## Decision

### 1. A `DomainError`, built and checked by the host

`cratestack-core` adds `DomainError` (`new(status, code, content_type, body)`, `json(status, code, body)`,
`with_header(name, value)`, `into_error()`) and the `#[non_exhaustive]` variant `CratestackError::Domain`.
Every check fails with the `#[non_exhaustive]` `DomainErrorInvalid`. Nothing is truncated or replaced without
telling the host. The conversion to `CratestackError` is explicit (`into_error`), with no `From` impl, as for
`AuthRefusal`.

### 2. REST passes the answer through, with no envelope

REST answers the domain error's status, `Content-Type` and body byte for byte, plus its extra headers and the
marker header `cratestack-domain-error: <code>`. This happens before content negotiation: the body has one
encoding, its own, whatever the request's `Accept` says. The marker is how a client tells a domain error
from any other non-2xx answer. A cross-origin browser reads it only when the server sends
`Access-Control-Expose-Headers: Cratestack-Domain-Error`.

### 3. Every other transport carries a `domainError` member

RPC unary, RPC batch frames, the terminal error frame of a stream or subscription, and the envelope where an
error must be an envelope (MCP) keep their own error body and add one member:

```json
{ "domainError": { "status": 410, "code": "window_closed", "contentType": "application/json", "body": "…" } }
```

`code` and `message` stay beside it: `message` is the status's reason phrase, never the body. An
`AuthRefusal` cannot set a member named `domainError`, so a refusal cannot pass for a domain error.

### 4. The body is UTF-8 text only

`body` is one string. It reaches the JSON and CBOR transports unchanged and is never re-serialised, so REST
answers it byte for byte and every client gets the same text back. JSON, `application/problem+json`, plain
text, XML and form bodies are all UTF-8. A binary error body is out of scope.

### 5. The body is capped at 64 KiB

`MAX_DOMAIN_ERROR_BODY_BYTES` is 64 KiB. The cap stays well under the RPC binding's re-buffer bound, so every
transport can carry the body. A larger body is refused with `DomainErrorInvalid::BodyTooLarge`; it is not
truncated.

### 6. The RPC code is derived from the status

An `RpcErrorBody` with a domain error has the `code` that `rpc_code_for_status(status)` gives: 401
`unauthenticated`, 403 `permission_denied`, 404 and 410 `not_found`, 409 `conflict`, 412 and 428
`failed_precondition`, 429 `resource_exhausted`, 503 and 504 `unavailable`, any other 4xx `invalid_argument`,
anything else `internal`. A client that does not read the member still branches sensibly. The application's
code is `domainError.code`. On REST, `CratestackError::code()` is `DOMAIN_ERROR`.

### 7. Extra headers ride on REST and RPC unary only

`with_header` adds a response header, such as `Retry-After`. It refuses the framing headers, the hop-by-hop
ones and the marker. REST and RPC unary answers send the extra headers. A batch frame, a stream's final item
and a subscription refusal have no headers of their own, so they do not. The headers are not part of the
member.

### 8. Clients read it typed, and nothing logs the body

- Rust: `ClientError::Domain` and `RpcClientError::Domain`. Over FFI it is `code: Remote`, with the raw body in
  `remote_body`.
- TypeScript: `CratestackDomainError`, as `.domain` on the error classes and from `domainErrorOf(error)`.
- Dart: `CratestackDomainError`, as the `domainError` getter on the exceptions and on `RpcErrorBody`, and
  `CratestackRestException.rawBody`.

`Display`, `Debug` and `detail()` show the status and the code, never the body or a header value.
`IdempotencyLayer` records and replays a domain error like any other 4xx or 5xx.

## Consequences

- A gateway keeps its upstream's error contract over REST, and its clients see the upstream's body exactly.
- Every transport and every client reads one shape. A client that does not know the member still sees a
  sensible RPC code and the status's reason phrase.
- REST error bodies are no longer always the envelope. A non-2xx REST answer marked with
  `cratestack-domain-error` is the application's body, in the application's content type, and a client must
  check the marker before it decodes an envelope. The generated clients do.
- The rule that an error body uses the negotiated response transport has an exception: a domain error answers
  in its own content type.
- A browser client on another origin needs the CORS expose header to tell a REST domain error apart.
- A subscription refused before it opens is answered with the member, not raw (`encode_subscribe_error`
  writes an `RpcErrorBody` in JSON). The framework's `docs/domain-errors.md` describes it as the raw REST
  answer, so the two need reconciling.
- The Rust client's `@stream` pump does not decode the terminal error item (CBOR tag 48900) for any error.
  There a domain error, like any other, arrives as a codec error.
- Additive: new types, a new variant of the `#[non_exhaustive]` `CratestackError`, `ClientError` and
  `RpcClientError`, and new client getters. An error without the member encodes as it did.

## Alternatives considered

- **Wrapping the body in the envelope.** Put the application's body in `details` or in a member of
  `CratestackErrorResponse` on REST too. It is what the framework already did with any host error, and it is
  the problem this ADR solves: a client that parses the upstream's shape cannot read it, and the REST status
  is still limited to the variants. Rejected for REST. It is kept where an error must be an envelope (MCP, RPC
  bodies), as the `domainError` member.
- **Arbitrary bytes.** REST could send any bytes. But an RPC error body, a batch frame and a stream's final
  item are JSON or CBOR, and in JSON arbitrary bytes need an encoding of their own, base64, that every client
  would have to undo. A UTF-8 string is the same text in all of them. Rejected: binary error bodies are out of
  scope.
- **Custom codes.** Let the application set the top-level RPC or REST `code` to its own string. Clients branch
  on CrateStack's fixed vocabulary, and some derive behaviour from it: a batch frame carries no HTTP status,
  so the Rust client and `@cratestack/link-batch` synthesise one from the code, and an unknown code becomes a
  500. Rejected: the code is derived from the status, and the application's code goes in `domainError.code`.

## Read Next

1. [Domain errors](/guides/domain-errors): the API, the wire on each transport, and each client.
2. [ADR 0005: RPC Binding for `transport rpc` Schemas](/internals/rpc-transport-adr): the `RpcErrorBody` the
   member rides on.
3. [ADR 0025: Host Wire Seams for the Rust Client](/internals/host-wire-seams-adr): the previous ADR.
