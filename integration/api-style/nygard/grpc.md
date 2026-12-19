# Build APIs between services with gRPC

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which style should we use for APIs between systems?

A shared API style makes services easier to consume, document, secure and test. Mixing styles without a reason increases the tooling and skills each team needs.

**Options considered:**

- REST described with OpenAPI
- GraphQL
- gRPC (chosen)
- Events and messages

## Decision

We will build APIs between services with gRPC.

_Add the reasons this answer fits your organization._

## Consequences

- We get fast, strongly typed calls between services.
- Browsers and third parties can't call it directly without a gateway.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/api-style).
