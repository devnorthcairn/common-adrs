# Write application logs as plain text lines

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** What format should application logs use?

Log format decides how quickly problems can be found across services and whether logs can feed alerts and dashboards. Agreeing standard fields, such as correlation IDs, matters as much as the format.

**Options considered:**

- Structured JSON
- OpenTelemetry log records
- Plain text lines (chosen)

## Decision

We will write application logs as plain text lines.

_Add the reasons this answer fits your organization._

## Consequences

- Logs are easy to read in a terminal.
- Searching and analyzing them across services is slow and unreliable.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/log-format).
