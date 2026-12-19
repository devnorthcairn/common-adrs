# Build APIs with GraphQL

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which style should we use for APIs between systems?

A shared API style makes services easier to consume, document, secure and test. Mixing styles without a reason increases the tooling and skills each team needs.

**Options considered:**

- REST described with OpenAPI
- GraphQL (chosen)
- gRPC
- Events and messages

## Decision

We will build APIs with GraphQL.

_Add the reasons this answer fits your organization._

## Consequences

- Clients fetch exactly the data they need in one request.
- Caching, rate limiting and query cost control need extra work.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/api-style).
