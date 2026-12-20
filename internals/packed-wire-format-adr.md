---
title: "ADR 0027: Packed Bodies"
description: A payload type that carries values and no names. Values stand in the order of the operation's wire shape, lists go by columns, and a digest over that shape says how a body is read. A schema that switches it on must say for each list whether equal values may show. Accepted; not served yet.
---

# ADR 0027: Packed Bodies

## Status

**Accepted**, 2026-12-20, by the maintainer. The number is the next free one: 0026 is
[Domain Errors](/internals/domain-errors-adr).

**No server and no client speaks this format yet.** [The state today](#the-state-today) says what exists.

It replaces the sketch of a codec with field ids in
[ADR 0006, section 9](/internals/cose-envelope-adr#_9-schema-bound-integer-keys-separate-codec-p3).

## Context

Every body repeats what both sides know already. `{"count":5,"name":"Ada"}` has 24 bytes as JSON and 17 as CBOR.
The two values alone need 5. In a list the names come back in every row.

[Compact keys](/guides/payload-size) replace the names by numbers. The numbers, the type mark of each value, and times
and ids as text are still sent. The contract holds all of that, so a body could leave it out.

## Decision

### 1. A payload type of its own

`application/vnd.cratestack.packed`. It is no CBOR, and it takes no parameter. JSON, CBOR and compact keys stay.

### 2. Values by position

A body holds the values of one operation in the order of its wire shape. Fields stand in the order of their names, and
each value takes the size of its type. A value has one spelling, and a reader refuses every other.

- **A missing value is null**, and costs one bit. A default is never left out silently, so a changed default cannot
  change what old bytes mean.
- **Lists go by columns:** first one field of all rows, then the next. A value that is the same in all rows is written once.

### 3. A digest over the wire shape

Without names a body cannot show that it was written for another contract. So it names its shape: SHA-256 over a
canonical text of the operation's fields, types and closed enums. The first 8 bytes travel in `Cratestack-Contract`.
An unknown digest is refused with `426`. There is no fallback.

```mermaid
flowchart LR
    S["Schema"] --> W["Wire shape of one operation<br/>fields, types, closed enums"]
    S --> N["Left out: permissions, limits,<br/>storage, names of types"]
    W --> D["Digest"]
    D --> C["Client writes the values<br/>and sends the digest"]
    C --> R{"Does the server<br/>know this digest?"}
    R -- yes --> Y["It reads the values<br/>by that shape"]
    R -- no --> F["426, the body is not read"]
```

**Why not the digest of the op contract?** It answers another question. It moves when a type is renamed, which changes no
byte here. And it does not say whether an enum is open, or which fields CrateStack's own types such as `Page` have.

### 4. Equal values are a side channel

A value that all rows share is written once. So the size of an answer tells whether the values are equal, also when the
answer is encrypted. Somebody who can add a row to a list can guess a value in another row. The size
then shows whether the guess was right. CrateStack cannot know whose data a row holds. The schema has to say it:

- `@share`: equal values may show. Right when all rows belong to the caller **and** nobody else can choose a value in them.
- `@no_share`: nothing is shared. Right for everything else, and in doubt. It can also stand on a single field.

**In a schema that switches packed on, every operation that returns a list must say one of the two.** `cratestack check`
and the build refuse the schema without it, and nothing turns that off. Other schemas need neither. `@no_share` will be
accepted before the format is served, so that a schema can be prepared. It has no effect on any body until then.

### 5. A budget of values

A few bytes can stand for very many rows, when all rows share one value. A limit on bytes does not see that. So a reader
counts values, and refuses a body before it reserves memory. The limit is set for each operation and is 65,536 values by
default. A batch has a number of its own, because it holds the calls of many operations.

## What was left out, and why

| Left out | Why |
|---|---|
| Field ids, in the schema or in a lockfile | A number on every field, to be kept right for ever. The digest does the same work without one |
| Arrays of CBOR values by position | Each value keeps its type mark, so most of the gain is lost |
| Compression instead | Small bodies get larger. Next to text that somebody else chose, the size can give a secret away |
| Reading a body without its contract | That needs the names. CBOR and JSON stay for tools and logs |
| Falling back to names when the digest is unknown | A wrong guess would be read as other values, without an error |

## Consequences

- A renamed field, a changed type or a new value in a closed enum ends old clients for that operation. The server can
  keep an old shape when the change allows it. A new permission or limit ends nobody.
- A packed body in a log or a network panel is bytes. Reading it needs the contract.
- The signature of ADR 0006 binds the digest of the op contract. For packed bodies it has to bind the wire-shape digest.
  That is a new binding version and needs an amendment of its own.
- REST, RPC and every generated client get the format together.

## The state today

In the main repository, unreleased:

- the codec, as the crate `cratestack-codec-packed`. It is not published, and nothing depends on it;
- the wire shape of each operation, derived from the schema. `cratestack contract shape` prints it.

Not there yet:

- serving: the switch is `transport rpc packed` (or `transport rest packed`). The parser and `cratestack check` know it, and the macros and generators refuse a schema that has it until a server sends packed bodies;
- the effect of `@share` and `@no_share` on a body. Both are in the parser, and `cratestack check` asks for one of them from every operation that answers a list, in a schema that switches packed on. Neither has any effect until packed bodies are served;
- the default of 65,536. The codec still allows 1,048,576 values for a request, and has no number for a batch;
- a shape for a model with a composite key (`@@id([a, b])`);
- an answer on `@no_share` for a `@computed` field. The parser refuses `@no_share` there for now. A computed value is sent like any other, and its size can show whether two values are equal, so the question is open; `@@no_share` on the model, or `@no_share` on the procedure, covers it;
- any server or client that sends a packed body.
