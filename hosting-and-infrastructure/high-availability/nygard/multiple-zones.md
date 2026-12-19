# Run critical services across several availability zones

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should critical services stay up if a server or zone fails?

High availability decides which failures users notice. Spreading across zones protects against more failures but costs more and can complicate stateful services.

**Options considered:**

- Spread across availability zones (chosen)
- Several instances in one location
- One instance, restored when it fails

## Decision

We will run critical services across several availability zones.

_Add the reasons this answer fits your organization._

## Consequences

- A zone failure doesn't take the service down.
- It costs more and adds latency between zones.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/high-availability).
