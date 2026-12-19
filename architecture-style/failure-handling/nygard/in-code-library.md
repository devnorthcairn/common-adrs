# Handle call failures with timeouts, retries and circuit breakers in code

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should services handle failures in the services they call?

When one service fails, the services that call it can fail too. A shared approach to timeouts, retries and isolation stops one fault becoming an outage across the system.

**Options considered:**

- Timeouts, retries and circuit breakers in code (chosen)
- Policies in a service mesh or gateway
- Make calls asynchronous through queues

## Decision

We will handle call failures with timeouts, retries and circuit breakers in code.

_Add the reasons this answer fits your organization._

## Consequences

- Each service controls how it handles failure.
- Teams must apply the same patterns consistently in every service.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/failure-handling).
