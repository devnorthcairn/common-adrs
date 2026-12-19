# Scale applications on a schedule for known peaks

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should applications scale to meet demand?

Scaling affects performance under load and what we pay when it is quiet. Automatic scaling needs applications designed for it, so the choice also shapes how they are built.

**Options considered:**

- Automatically on load
- On a schedule for known peaks (chosen)
- Provision for peak all the time
- Manually when needed

## Decision

We will scale applications on a schedule for known peaks.

_Add the reasons this answer fits your organization._

## Consequences

- Predictable peaks are covered without surprises.
- Unexpected spikes are not handled.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/scaling).
