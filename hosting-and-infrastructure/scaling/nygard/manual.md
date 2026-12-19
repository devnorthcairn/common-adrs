# Scale applications manually when needed

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should applications scale to meet demand?

Scaling affects performance under load and what we pay when it is quiet. Automatic scaling needs applications designed for it, so the choice also shapes how they are built.

**Options considered:**

- Automatically on load
- On a schedule for known peaks
- Provision for peak all the time
- Manually when needed (chosen)

## Decision

We will scale applications manually when needed.

_Add the reasons this answer fits your organization._

## Consequences

- There is no automation to build or tune.
- Someone has to notice and react, often after users are affected.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/scaling).
