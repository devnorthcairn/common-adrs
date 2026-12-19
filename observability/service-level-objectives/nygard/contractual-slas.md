# Set reliability targets from contractual SLAs

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we set reliability targets for services?

Reliability targets turn "the service should be up" into something measurable. They help teams decide when to slow down and fix reliability rather than ship more features.

**Options considered:**

- Service level objectives with error budgets
- Contractual SLAs only (chosen)
- A single uptime target
- No formal targets

## Decision

We will set reliability targets from contractual SLAs.

_Add the reasons this answer fits your organization._

## Consequences

- Targets match what customers are promised.
- Problems are noticed late, when the SLA is already at risk.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/service-level-objectives).
