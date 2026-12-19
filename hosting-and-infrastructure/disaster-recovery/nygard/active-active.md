# Run critical systems in two regions at once

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we recover if we lose a whole region or data center?

Losing a region or data center is rare but long and disruptive. The approach decides recovery time, ongoing cost and how much complexity the team takes on.

**Options considered:**

- Run in two regions at once (chosen)
- Warm standby in a second region
- Restore from backups in another region
- Wait for the region and rebuild there

## Decision

We will run critical systems in two regions at once.

_Add the reasons this answer fits your organization._

## Consequences

- Losing a region causes little or no outage.
- It roughly doubles running costs, and data must stay consistent across regions.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/disaster-recovery).
