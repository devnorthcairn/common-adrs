# Check availability with tests in our monitoring tool

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we check that services are up from a user's point of view?

Internal metrics can look healthy while users can't reach a service. Checks from outside show what users actually experience and catch DNS, certificate and network problems.

**Options considered:**

- Availability tests in our monitoring tool (chosen)
- A dedicated uptime monitoring service
- Scripted user journeys
- We rely on users and internal monitoring

## Decision

We will check availability with tests in our monitoring tool.

_Add the reasons this answer fits your organization._

## Consequences

- Checks and alerts live alongside other telemetry.
- Checks usually run from the provider's regions only.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/synthetic-monitoring).
