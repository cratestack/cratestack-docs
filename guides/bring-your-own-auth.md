---
title: Bring your own auth library
description: Plug CrateStack's own authentication or an external library such as Authkestra into a server through the one AuthProvider seam, with two worked recipes taken from the examples/auth-pluggable example.
---

# Bring your own auth library

*(Since 0.17.1, [cratestack#1243](https://github.com/cratestack/cratestack/issues/1243) and [#1245](https://github.com/cratestack/cratestack/issues/1245), [ADR 0021](/internals/auth-seam-adr).)*
CrateStack does not authenticate requests itself. Your application hands the generated router one
[`AuthProvider`](/guides/auth-provider), and CrateStack's own providers and an external library
plug in through that same trait. No framework crate depends on an auth library, and a CI check
(`.ci/auth-independence-check.sh`, with `.ci/auth-pluggable-check.sh` for the example) fails if one does.
**CrateStack does not depend on Authkestra**: only the example below does, as its own workspace.

You choose either way from one place, the provider you pass to the router:

```rust
let router = cratestack_schema::axum::router(db, procedures, CborCodec, provider);
```

A provider does four things:

1. Reads the credential from the [canonical `RequestContext`](/guides/auth-provider#what-the-provider-is-given): `method`, `path` (no mount prefix), `query`, `headers`, `body`, `extensions`.
2. Verifies it with your library.
3. Returns a context built with `CratestackContext::builder(sub)`, filling the [reserved claims](/guides/auth-provider#the-principal-contract) (`roles`, `amr`, `acr`, `auth_time`, `cnf.jkt`) so that `hasRole(..)` and [`@authn`](/reference/auth-support-matrix#authentication-requirements-authn) work the same under every provider.
4. Refuses with an [`AuthRefusal`](/guides/auth-provider#refusing-a-request), so the client reads the same `code`, `details` and `WWW-Authenticate` on every transport.

[`examples/auth-pluggable`](https://github.com/cratestack/cratestack/tree/main/examples/auth-pluggable)
runs one schema and one test suite against three providers, one file each. The schema declares only
`@allow(auth() != null)` and `@allow(hasRole("admin"))`, and knows nothing of the provider.

## Recipe A: CrateStack's own providers

`inhouse.rs` is 45 lines. `SignedRequestAuthProvider` (`cratestack-auth`) verifies a signed
`Authorization: Signature` request, and `CoseAuthProvider` (`cratestack-cose`, `features = ["auth"]`)
wraps it so that a COSE-verified signer authenticates too:

```rust
let mapper = PrincipalMapper::custom(move |principal, role, allow_services| {
    if principal.user.is_some() || !allow_services {
        return principal_to_cratestack_context(principal, role, allow_services);
    }
    let key = &principal.transport.key_id;
    let role = if admins.contains(key) { "admin" } else { "caller" };
    Ok(CratestackContext::builder(format!("svc:{key}")).roles([role]).build())
});
let signed = SignedRequestAuthProvider::new(verifier)
    .allow_transport_callers(TransportCallerMode::AllMethods)
    .principal_mapper(mapper);
let provider = CoseAuthProvider::new(signed, devices).with_service_keys(services);
```

The custom mapper is only there to give service keys a role. Without it,
`PrincipalMapper::product()` is the default, and `PrincipalMapper::contract([..])` emits only the
contract names. See [Signed transport](/guides/signed-transport#authenticate-a-signer) for the COSE side.

## Recipe B: Authkestra

Authkestra documents its own side; see [its repository](https://github.com/Authkestra/authkestra).
The example pins it to one commit, so a bump is a deliberate change. Both providers implement
`AuthProvider` and `credential`, so a [chain](/guides/auth-provider#composing-providers) skips them
when the request carries none of their credential.

### Device signatures (`authkestra-devsig`)

`devsig.rs` is 72 lines. It builds `authkestra_devsig::SignedRequest` from the canonical request
and maps the verified device identity onto the principal contract:

```rust
let signed = SignedRequest {
    signature: header(request, "x-signature"),
    attestation: header(request, "x-attestation"),
    method: request.method,
    path: request.path,
    query: request.query,
    body: (!request.body.is_empty()).then_some(request.body),
};
let device = authkestra_devsig::verify(&signed, &self.config, &self.jwks, &*self.replay)
    .await
    .map_err(refusal)?;
Ok(CratestackContext::builder(device.subject)
    .roles(roles)
    .amr(["pop"])                       // possession of the device key
    .cnf_jkt(device.key_thumbprint)
    .build())
```

`auth_time` stays unset: the signature time is not a user authentication, so a procedure with
`@authn(maxAge: ..)` will step the caller up. Authkestra's own axum adapter answers a refusal with
plain text, so the provider gives the refusal its code, which a device client sorts by:

```rust
AuthRefusal::unauthenticated("device signature refused")
    .with_member("error", Value::String(error.code().to_owned()))
    .into_error()
```

### A JWT strategy (`authkestra-resource`)

`oidc.rs` is 106 lines. It wraps `JwtStrategy`, with an access token from `authkestra-op` bound to
the client's key by DPoP (RFC 9449). `JwtStrategy::authenticate` takes `http::request::Parts`, so the
provider rebuilds them from the canonical request (`htm` and `htu` come from its method and path), then maps
the token's claims: `sub`, `roles`, the top-level `amr`, `acr` and `auth_time`, and `cnf.jkt`. Its
`credential` answers `Present` for `Authorization: DPoP ..`, `Malformed` for another scheme and
`Absent` for none. A token it refuses becomes:

```rust
AuthRefusal::unauthenticated("invalid DPoP-bound token")
    .with_member("error", Value::String("invalid_token".to_owned()))
    .with_challenge(r#"DPoP error="invalid_token", algs="EdDSA ES256""#)
    .into_error()
```

A DPoP proof's `htu` is checked against `dpop_resource_origin` plus the declared route, without the
mount prefix. A service mounted under `/v1` therefore puts the prefix in that origin
(`https://api.example.com/v1`), so a client signing the URL it really sends signs the same bytes.

## Prove it with the conformance kit

Each provider's test says how to sign a request as an ordinary user and as an admin, and names a
credential the provider refuses. The [conformance kit](/guides/auth-provider#testing-a-provider-the-conformance-kit)
then checks REST, RPC unary and batch (at the root and under a prefix) and MCP: the same subject, the same
refusal, the canonical request exactly, one call per request.

```bash
cd examples/auth-pluggable
cargo test --locked
```

## What your library still owes you

| | in-house (the example's mapper) | device signatures | JWT with DPoP |
|---|---|---|---|
| `sub` | `svc:<keyId>`, or `cose:<thumbprint>` | the attestation's `sub` | the token's `sub` |
| `auth_time`, `acr` | none | none | the token's claims |
| `amr` | none | `["pop"]` | the token's claim |
| refusal | `401`, no member | `401` with `error: "<code>"` | `401`, `error: "invalid_token"` and a `DPoP` challenge |

A claim a provider leaves unset fails an `@authn` requirement closed. To re-prove a caller, see
[Step-up examples](/guides/step-up-examples).
