# Integrate systems mainly through events and messages

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which style should we use for APIs between systems?

A shared API style makes services easier to consume, document, secure and test. Mixing styles without a reason increases the tooling and skills each team needs.

**Options considered:**

- REST described with OpenAPI
- GraphQL
- gRPC
- Events and messages (chosen)

## Decision

We will integrate systems mainly through events and messages.

_Add the reasons this answer fits your organization._

## Consequences

- Systems stay loosely coupled and can work while others are down.
- Flows are harder to trace, and data is only eventually consistent.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/api-style).
