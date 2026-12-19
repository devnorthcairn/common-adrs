# Structure applications as event-driven serverless functions

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should our applications be structured?

An application's structure shapes how teams work, how it is deployed and how it grows. Agreeing a default avoids adopting distributed complexity before it is needed.

**Options considered:**

- Modular monolith
- Microservices
- Event-driven serverless (chosen)
- Single application

## Decision

We will structure applications as event-driven serverless functions.

_Add the reasons this answer fits your organization._

## Consequences

- Components scale on demand and cost little when idle.
- Flows are spread across many functions, which makes them harder to follow and test.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/application-architecture).
