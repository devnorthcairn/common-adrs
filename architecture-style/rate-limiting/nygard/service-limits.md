# Apply rate limits within each service

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we protect services from traffic spikes and abuse?

Without limits, a traffic spike or a misbehaving client can take a service down for everyone. Where limits sit decides how consistent and how precise they are.

**Options considered:**

- Rate limits at the gateway or edge
- Rate limits in each service (chosen)
- Queue work and shed excess load
- Scale to absorb it

## Decision

We will apply rate limits within each service.

_Add the reasons this answer fits your organization._

## Consequences

- Limits can reflect what each operation costs.
- Every team builds and maintains its own limits.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/rate-limiting).
