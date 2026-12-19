# Recover by restoring from backups into another region

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we recover if we lose a whole region or data center?

Losing a region or data center is rare but long and disruptive. The approach decides recovery time, ongoing cost and how much complexity the team takes on.

**Options considered:**

- Run in two regions at once
- Warm standby in a second region
- Restore from backups in another region (chosen)
- Wait for the region and rebuild there

## Decision

We will recover by restoring from backups into another region.

_Add the reasons this answer fits your organization._

## Consequences

- Ongoing cost is low.
- Recovery takes hours or days and needs a rehearsed, automated rebuild.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/disaster-recovery).
