# Wait for the affected region to recover and rebuild there

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we recover if we lose a whole region or data center?

Losing a region or data center is rare but long and disruptive. The approach decides recovery time, ongoing cost and how much complexity the team takes on.

**Options considered:**

- Run in two regions at once
- Warm standby in a second region
- Restore from backups in another region
- Wait for the region and rebuild there (chosen)

## Decision

We will wait for the affected region to recover and rebuild there.

_Add the reasons this answer fits your organization._

## Consequences

- There is no cost for a second region.
- An outage lasts as long as the provider's.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/disaster-recovery).
