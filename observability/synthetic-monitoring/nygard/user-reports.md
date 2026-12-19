# Rely on internal monitoring and user reports for availability

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we check that services are up from a user's point of view?

Internal metrics can look healthy while users can't reach a service. Checks from outside show what users actually experience and catch DNS, certificate and network problems.

**Options considered:**

- Availability tests in our monitoring tool
- A dedicated uptime monitoring service
- Scripted user journeys
- We rely on users and internal monitoring (chosen)

## Decision

We will rely on internal monitoring and user reports for availability.

_Add the reasons this answer fits your organization._

## Consequences

- There's nothing extra to set up.
- Some outages are found by customers first.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/synthetic-monitoring).
