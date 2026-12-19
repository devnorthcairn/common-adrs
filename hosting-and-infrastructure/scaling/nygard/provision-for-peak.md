# Provision enough capacity for peak load at all times

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should applications scale to meet demand?

Scaling affects performance under load and what we pay when it is quiet. Automatic scaling needs applications designed for it, so the choice also shapes how they are built.

**Options considered:**

- Automatically on load
- On a schedule for known peaks
- Provision for peak all the time (chosen)
- Manually when needed

## Decision

We will provision enough capacity for peak load at all times.

_Add the reasons this answer fits your organization._

## Consequences

- Performance is predictable and there is little to manage.
- We pay for unused capacity most of the time.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/scaling).
