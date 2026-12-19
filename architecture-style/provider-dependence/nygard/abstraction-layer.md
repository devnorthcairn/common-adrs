# Hide provider services behind our own interfaces

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How much should we depend on one cloud provider's services?

Provider-specific services speed up delivery but make it harder to change provider. A shared stance helps teams choose services consistently and makes the lock-in trade-off explicit.

**Options considered:**

- Use their managed services freely
- Prefer portable, open technology
- Hide providers behind our own interfaces (chosen)
- Run critical systems on more than one provider

## Decision

We will hide provider services behind our own interfaces.

_Add the reasons this answer fits your organization._

## Consequences

- Swapping a provider service touches less code.
- The abstraction takes effort and can limit useful provider features.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/provider-dependence).
