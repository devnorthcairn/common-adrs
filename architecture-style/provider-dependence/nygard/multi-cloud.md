# Run critical systems on more than one cloud provider

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How much should we depend on one cloud provider's services?

Provider-specific services speed up delivery but make it harder to change provider. A shared stance helps teams choose services consistently and makes the lock-in trade-off explicit.

**Options considered:**

- Use their managed services freely
- Prefer portable, open technology
- Hide providers behind our own interfaces
- Run critical systems on more than one provider (chosen)

## Decision

We will run critical systems on more than one cloud provider.

_Add the reasons this answer fits your organization._

## Consequences

- No single provider failure or price change can stop us.
- Skills, tooling and costs roughly double for those systems.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/provider-dependence).
