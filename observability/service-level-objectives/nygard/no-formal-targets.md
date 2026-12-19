# Run services without formal reliability targets

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we set reliability targets for services?

Reliability targets turn "the service should be up" into something measurable. They help teams decide when to slow down and fix reliability rather than ship more features.

**Options considered:**

- Service level objectives with error budgets
- Contractual SLAs only
- A single uptime target
- No formal targets (chosen)

## Decision

We will run services without formal reliability targets.

_Add the reasons this answer fits your organization._

## Consequences

- There's no measurement overhead.
- Teams have no shared basis for reliability trade-offs.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/service-level-objectives).
