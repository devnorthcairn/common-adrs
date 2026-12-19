# Check availability with a dedicated uptime monitoring service

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we check that services are up from a user's point of view?

Internal metrics can look healthy while users can't reach a service. Checks from outside show what users actually experience and catch DNS, certificate and network problems.

**Options considered:**

- Availability tests in our monitoring tool
- A dedicated uptime monitoring service (chosen)
- Scripted user journeys
- We rely on users and internal monitoring

## Decision

We will check availability with a dedicated uptime monitoring service.

_Add the reasons this answer fits your organization._

## Consequences

- Checks run independently of our main provider and can feed a status page.
- It is another tool and alert source to manage.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/synthetic-monitoring).
