# Run one instance and restore it when it fails

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should critical services stay up if a server or zone fails?

High availability decides which failures users notice. Spreading across zones protects against more failures but costs more and can complicate stateful services.

**Options considered:**

- Spread across availability zones
- Several instances in one location
- One instance, restored when it fails (chosen)

## Decision

We will run one instance and restore it when it fails.

_Add the reasons this answer fits your organization._

## Consequences

- It is the simplest and cheapest set-up.
- Every failure is an outage until the restore completes.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/high-availability).
