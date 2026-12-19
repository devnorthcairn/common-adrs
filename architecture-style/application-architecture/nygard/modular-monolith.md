# Structure applications as modular monoliths

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should our applications be structured?

An application's structure shapes how teams work, how it is deployed and how it grows. Agreeing a default avoids adopting distributed complexity before it is needed.

**Options considered:**

- Modular monolith (chosen)
- Microservices
- Event-driven serverless
- Single application

## Decision

We will structure applications as modular monoliths.

_Add the reasons this answer fits your organization._

## Consequences

- We deploy one unit with clear internal boundaries, keeping operations simple.
- Parts can't be scaled or released independently.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/application-architecture).
