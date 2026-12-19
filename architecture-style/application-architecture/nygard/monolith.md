# Structure applications as a single deployable application

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should our applications be structured?

An application's structure shapes how teams work, how it is deployed and how it grows. Agreeing a default avoids adopting distributed complexity before it is needed.

**Options considered:**

- Modular monolith
- Microservices
- Event-driven serverless
- Single application (chosen)

## Decision

We will structure applications as a single deployable application.

_Add the reasons this answer fits your organization._

## Consequences

- Development and deployment are simple while the system is small.
- Without internal boundaries, change gets harder as the code grows.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/application-architecture).
