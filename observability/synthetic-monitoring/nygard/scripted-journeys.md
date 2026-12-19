# Check availability with scripted user journeys

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we check that services are up from a user's point of view?

Internal metrics can look healthy while users can't reach a service. Checks from outside show what users actually experience and catch DNS, certificate and network problems.

**Options considered:**

- Availability tests in our monitoring tool
- A dedicated uptime monitoring service
- Scripted user journeys (chosen)
- We rely on users and internal monitoring

## Decision

We will check availability with scripted user journeys.

_Add the reasons this answer fits your organization._

## Consequences

- Key journeys such as sign-in and checkout are tested continuously.
- Scripts need maintaining as the interface changes.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/synthetic-monitoring).
