# Keep security and audit logs for at least a year

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How long should we keep logs and telemetry?

Logs are essential for investigations but grow quickly and may contain personal data. A shared retention rule balances cost, privacy and the ability to look back.

**Options considered:**

- About 30 days
- About 90 days
- Recent logs hot, older logs archived
- A year or more for security and audit logs (chosen)

## Decision

We will keep security and audit logs for at least a year.

_Add the reasons this answer fits your organization._

## Consequences

- Investigations and audits can look back far enough.
- Storage costs and personal data in logs need managing.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/log-retention).
