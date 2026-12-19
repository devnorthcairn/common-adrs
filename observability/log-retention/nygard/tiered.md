# Keep recent logs searchable and archive older logs

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How long should we keep logs and telemetry?

Logs are essential for investigations but grow quickly and may contain personal data. A shared retention rule balances cost, privacy and the ability to look back.

**Options considered:**

- About 30 days
- About 90 days
- Recent logs hot, older logs archived (chosen)
- A year or more for security and audit logs

## Decision

We will keep recent logs searchable and archive older logs.

_Add the reasons this answer fits your organization._

## Consequences

- Long retention is affordable.
- Searching archived logs is slow and may cost extra.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/log-retention).
