# Commit to reserved capacity or savings plans for steady workloads

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we buy cloud capacity?

Cloud providers discount capacity that is committed in advance or can be interrupted. Matching how capacity is bought to how workloads behave can cut costs substantially.

**Options considered:**

- Pay as you go
- Commit for steady workloads (chosen)
- Spot capacity for interruptible work

## Decision

We will commit to reserved capacity or savings plans for steady workloads.

_Add the reasons this answer fits your organization._

## Consequences

- Steady workloads cost significantly less.
- We pay for the commitment even if usage falls or plans change.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/cloud-capacity-purchasing).
