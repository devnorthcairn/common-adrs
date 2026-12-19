# Have each application keep its own audit log

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we keep an audit trail of who did what?

An audit trail shows who did what and when, for security investigations, compliance and resolving disputes. What is recorded, how long it is kept and who can change it decide whether it can be trusted.

**Options considered:**

- A central, tamper-evident audit log
- The platform's built-in activity logs
- Each application keeps its own (chosen)
- Ordinary application logs

## Decision

We will have each application keep its own audit log.

_Add the reasons this answer fits your organization._

## Consequences

- Each application records what matters for its domain.
- Following one person's actions across systems is slow.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/audit-logging).
