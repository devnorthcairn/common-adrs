# Structure applications as microservices

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should our applications be structured?

An application's structure shapes how teams work, how it is deployed and how it grows. Agreeing a default avoids adopting distributed complexity before it is needed.

**Options considered:**

- Modular monolith
- Microservices (chosen)
- Event-driven serverless
- Single application

## Decision

We will structure applications as microservices.

_Add the reasons this answer fits your organization._

## Consequences

- Teams can build, release and scale services independently.
- We take on distributed-system complexity in networking, data and monitoring.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/application-architecture).
