# Rely on the cloud and SaaS platforms' built-in activity logs

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we keep an audit trail of who did what?

An audit trail shows who did what and when, for security investigations, compliance and resolving disputes. What is recorded, how long it is kept and who can change it decide whether it can be trusted.

**Options considered:**

- A central, tamper-evident audit log
- The platform's built-in activity logs (chosen)
- Each application keeps its own
- Ordinary application logs

## Decision

We will rely on the cloud and SaaS platforms' built-in activity logs.

_Add the reasons this answer fits your organization._

## Consequences

- Administrative actions are captured with little effort.
- Actions inside our own applications aren't recorded.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/audit-logging).
