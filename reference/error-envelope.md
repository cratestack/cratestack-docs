---
title: Error envelope
description: The body every CrateStack transport answers an error with, the codes an authentication refusal carries on REST and RPC, and the members an AuthRefusal adds.
---

# Error envelope

An error answers with the status and a body of `code`, `message` and `details`. The same names are used
by REST and RPC, in JSON and in CBOR; an application's own [domain error](/guides/domain-errors) is the exception, with its own status and body.

```json
{ "code": "UNAUTHORIZED", "message": "attestation expired", "details": null, "error": "attestation_expired" }
```

| Member | Meaning |
|---|---|
| `code` | stable and machine-readable: REST `UPPER_SNAKE`, RPC `lower_snake` |
| `message` | public and safe to show. A 500 has a fixed message; its private detail is logged only |
| `details` | structured, public, or `null`/absent |
| any other | a top-level member an [`AuthRefusal`](/guides/auth-provider#refusing-a-request) added. A client keeps every one it does not know (`extra`) |

An error that is not a refusal has no extra members and encodes as it always did.

## Authentication codes

*(Since 0.17.1, [cratestack#1208](https://github.com/cratestack/cratestack/issues/1208).)*

| Cause | Status | REST `code` | RPC `code` |
|---|---|---|---|
| `CratestackError::Unauthorized`, or `AuthRefusal::unauthenticated` | 401 | `UNAUTHORIZED` | `unauthenticated` |
| `CratestackError::Forbidden`, or `AuthRefusal::forbidden` | 403 | `FORBIDDEN` | `permission_denied` |
| a step-up (`@authn` unmet) | 401 | `UNAUTHORIZED` | `unauthenticated` |
| a provider that cannot decide (`Unavailable`) | 503 | `UNAVAILABLE` | `unavailable` |

A refusal never changes `code`: a client that ignores the rest reads it as a plain 401 or 403.
A refusal's `WWW-Authenticate` challenges travel as headers, not in the body. A batch frame, a stream's
final item and a WebTransport frame have no headers, so a client reads no challenges there.

## The step-up refusal

An unmet [`@authn`](/reference/auth-support-matrix#authentication-requirements-authn) is a 401 with the
member `error: "insufficient_user_authentication"` ([RFC 9470](https://www.rfc-editor.org/rfc/rfc9470)) and:

| `details` key | Present when | Value |
|---|---|---|
| `max_age` | `maxAge` is declared | seconds |
| `acr_values` | `acr` is declared | list of classes |
| `amr` | `amr` is declared | list of methods |
| `unmet` | always | which of `max_age`, `acr`, `amr` the caller failed, in that order |

On REST the challenge is `WWW-Authenticate: Bearer error="insufficient_user_authentication", error_description="step-up authentication required"`, plus `max_age` and `acr_values` when declared.

## A live stream that ends

A subscription the server ends sends one final error frame whose `details` is `{"reason": ".."}`. See [Subscriptions](/guides/subscriptions).

## See also

- [Auth Provider](/guides/auth-provider#refusing-a-request), to produce a refusal and to read it in each generated client
- [Step-up examples](/guides/step-up-examples)
