# Use spot capacity for work that can be interrupted

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we buy cloud capacity?

Cloud providers discount capacity that is committed in advance or can be interrupted. Matching how capacity is bought to how workloads behave can cut costs substantially.

**Options considered:**

- Pay as you go
- Commit for steady workloads
- Spot capacity for interruptible work (chosen)

## Decision

We will use spot capacity for work that can be interrupted.

_Add the reasons this answer fits your organization._

## Consequences

- Batch and fault-tolerant work runs at a deep discount.
- Instances can be taken away at short notice, so work must cope with that.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/cloud-capacity-purchasing).
