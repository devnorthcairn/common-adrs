# Rely on scaling to absorb traffic spikes

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we protect services from traffic spikes and abuse?

Without limits, a traffic spike or a misbehaving client can take a service down for everyone. Where limits sit decides how consistent and how precise they are.

**Options considered:**

- Rate limits at the gateway or edge
- Rate limits in each service
- Queue work and shed excess load
- Scale to absorb it (chosen)

## Decision

We will rely on scaling to absorb traffic spikes.

_Add the reasons this answer fits your organization._

## Consequences

- Legitimate users are not turned away.
- Abuse and spikes can drive up costs or overwhelm what can't scale.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/rate-limiting).
