# Build APIs as REST described with OpenAPI

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which style should we use for APIs between systems?

A shared API style makes services easier to consume, document, secure and test. Mixing styles without a reason increases the tooling and skills each team needs.

**Options considered:**

- REST described with OpenAPI (chosen)
- GraphQL
- gRPC
- Events and messages

## Decision

We will build APIs as REST described with OpenAPI.

_Add the reasons this answer fits your organization._

## Consequences

- APIs are widely understood, cacheable and easy to call from any client.
- Clients may need several calls or receive more data than they need.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/api-style).
