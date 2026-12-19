# Handle call failures with policies in a service mesh or gateway

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should services handle failures in the services they call?

When one service fails, the services that call it can fail too. A shared approach to timeouts, retries and isolation stops one fault becoming an outage across the system.

**Options considered:**

- Timeouts, retries and circuit breakers in code
- Policies in a service mesh or gateway (chosen)
- Make calls asynchronous through queues

## Decision

We will handle call failures with policies in a service mesh or gateway.

_Add the reasons this answer fits your organization._

## Consequences

- Behavior is consistent and changed in one place.
- It adds infrastructure to run, and code can't easily tailor the response.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/failure-handling).
