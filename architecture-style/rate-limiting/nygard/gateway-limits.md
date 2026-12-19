# Apply rate limits at the API gateway or edge

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we protect services from traffic spikes and abuse?

Without limits, a traffic spike or a misbehaving client can take a service down for everyone. Where limits sit decides how consistent and how precise they are.

**Options considered:**

- Rate limits at the gateway or edge (chosen)
- Rate limits in each service
- Queue work and shed excess load
- Scale to absorb it

## Decision

We will apply rate limits at the API gateway or edge.

_Add the reasons this answer fits your organization._

## Consequences

- Limits are applied before traffic reaches services and are managed centrally.
- Limits can't easily reflect the cost of each operation.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/rate-limiting).
