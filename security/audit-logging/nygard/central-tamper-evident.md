# Keep audit events in a central, tamper-evident log

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we keep an audit trail of who did what?

An audit trail shows who did what and when, for security investigations, compliance and resolving disputes. What is recorded, how long it is kept and who can change it decide whether it can be trusted.

**Options considered:**

- A central, tamper-evident audit log (chosen)
- The platform's built-in activity logs
- Each application keeps its own
- Ordinary application logs

## Decision

We will keep audit events in a central, tamper-evident log.

_Add the reasons this answer fits your organization._

## Consequences

- Investigations and audits can rely on a complete, trustworthy record.
- Every system must send consistent events, and the log needs its own access controls.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/audit-logging).
