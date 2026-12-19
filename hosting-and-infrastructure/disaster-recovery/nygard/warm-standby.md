# Keep a scaled-down standby of critical systems in a second region

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we recover if we lose a whole region or data center?

Losing a region or data center is rare but long and disruptive. The approach decides recovery time, ongoing cost and how much complexity the team takes on.

**Options considered:**

- Run in two regions at once
- Warm standby in a second region (chosen)
- Restore from backups in another region
- Wait for the region and rebuild there

## Decision

We will keep a scaled-down standby of critical systems in a second region.

_Add the reasons this answer fits your organization._

## Consequences

- Recovery takes minutes to hours by scaling up the standby.
- The standby costs money and must be kept in step with production.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/disaster-recovery).
