# Use the cloud provider's managed services freely

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How much should we depend on one cloud provider's services?

Provider-specific services speed up delivery but make it harder to change provider. A shared stance helps teams choose services consistently and makes the lock-in trade-off explicit.

**Options considered:**

- Use their managed services freely (chosen)
- Prefer portable, open technology
- Hide providers behind our own interfaces
- Run critical systems on more than one provider

## Decision

We will use the cloud provider's managed services freely.

_Add the reasons this answer fits your organization._

## Consequences

- We build faster and run less ourselves.
- Moving to another provider later would be costly.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/provider-dependence).
