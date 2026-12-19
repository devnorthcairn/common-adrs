# Queue work and shed excess load when services are overloaded

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we protect services from traffic spikes and abuse?

Without limits, a traffic spike or a misbehaving client can take a service down for everyone. Where limits sit decides how consistent and how precise they are.

**Options considered:**

- Rate limits at the gateway or edge
- Rate limits in each service
- Queue work and shed excess load (chosen)
- Scale to absorb it

## Decision

We will queue work and shed excess load when services are overloaded.

_Add the reasons this answer fits your organization._

## Consequences

- Services stay up under heavy load, with some requests turned away.
- Clients must handle rejected or delayed requests.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/rate-limiting).
