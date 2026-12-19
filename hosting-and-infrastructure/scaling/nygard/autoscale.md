# Scale applications automatically based on load

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should applications scale to meet demand?

Scaling affects performance under load and what we pay when it is quiet. Automatic scaling needs applications designed for it, so the choice also shapes how they are built.

**Options considered:**

- Automatically on load (chosen)
- On a schedule for known peaks
- Provision for peak all the time
- Manually when needed

## Decision

We will scale applications automatically based on load.

_Add the reasons this answer fits your organization._

## Consequences

- Capacity follows demand and cost falls when it is quiet.
- Apps must start quickly and run as several instances, and limits stop runaway costs.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/scaling).
