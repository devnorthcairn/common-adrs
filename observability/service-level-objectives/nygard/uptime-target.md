# Set one uptime target for each service

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we set reliability targets for services?

Reliability targets turn "the service should be up" into something measurable. They help teams decide when to slow down and fix reliability rather than ship more features.

**Options considered:**

- Service level objectives with error budgets
- Contractual SLAs only
- A single uptime target (chosen)
- No formal targets

## Decision

We will set one uptime target for each service.

_Add the reasons this answer fits your organization._

## Consequences

- It is simple to measure and report.
- Slow or partly broken services can still count as up.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/service-level-objectives).
