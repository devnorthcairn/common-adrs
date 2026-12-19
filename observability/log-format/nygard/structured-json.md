# Write application logs as structured JSON

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** What format should application logs use?

Log format decides how quickly problems can be found across services and whether logs can feed alerts and dashboards. Agreeing standard fields, such as correlation IDs, matters as much as the format.

**Options considered:**

- Structured JSON (chosen)
- OpenTelemetry log records
- Plain text lines

## Decision

We will write application logs as structured JSON.

_Add the reasons this answer fits your organization._

## Consequences

- Logs are easy to search, filter and turn into metrics.
- Raw logs are harder for people to read without tools.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/log-format).
