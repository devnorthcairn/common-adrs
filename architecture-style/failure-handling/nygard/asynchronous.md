# Avoid failing calls by communicating asynchronously through queues

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should services handle failures in the services they call?

When one service fails, the services that call it can fail too. A shared approach to timeouts, retries and isolation stops one fault becoming an outage across the system.

**Options considered:**

- Timeouts, retries and circuit breakers in code
- Policies in a service mesh or gateway
- Make calls asynchronous through queues (chosen)

## Decision

We will avoid failing calls by communicating asynchronously through queues.

_Add the reasons this answer fits your organization._

## Consequences

- A slow or failed service doesn't block its callers.
- Callers can't get an immediate answer, and flows are harder to trace.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/failure-handling).
