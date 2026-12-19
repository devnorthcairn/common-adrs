# Use ordinary application logs as the audit trail

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we keep an audit trail of who did what?

An audit trail shows who did what and when, for security investigations, compliance and resolving disputes. What is recorded, how long it is kept and who can change it decide whether it can be trusted.

**Options considered:**

- A central, tamper-evident audit log
- The platform's built-in activity logs
- Each application keeps its own
- Ordinary application logs (chosen)

## Decision

We will use ordinary application logs as the audit trail.

_Add the reasons this answer fits your organization._

## Consequences

- There is nothing extra to build.
- Logs can be changed or deleted and are often kept too briefly for audits.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/audit-logging).
