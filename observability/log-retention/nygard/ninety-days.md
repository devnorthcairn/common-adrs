# Keep logs and telemetry for about 90 days

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How long should we keep logs and telemetry?

Logs are essential for investigations but grow quickly and may contain personal data. A shared retention rule balances cost, privacy and the ability to look back.

**Options considered:**

- About 30 days
- About 90 days (chosen)
- Recent logs hot, older logs archived
- A year or more for security and audit logs

## Decision

We will keep logs and telemetry for about 90 days.

_Add the reasons this answer fits your organization._

## Consequences

- Most investigations and trend analysis are covered.
- Costs are higher, especially for verbose logs.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/log-retention).
