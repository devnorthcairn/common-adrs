# Prefer portable, open technologies over provider-specific services

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How much should we depend on one cloud provider's services?

Provider-specific services speed up delivery but make it harder to change provider. A shared stance helps teams choose services consistently and makes the lock-in trade-off explicit.

**Options considered:**

- Use their managed services freely
- Prefer portable, open technology (chosen)
- Hide providers behind our own interfaces
- Run critical systems on more than one provider

## Decision

We will prefer portable, open technologies over provider-specific services.

_Add the reasons this answer fits your organization._

## Consequences

- Workloads can move between providers or on-premises more easily.
- We run and maintain more ourselves and miss some managed features.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/provider-dependence).
