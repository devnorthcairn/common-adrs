# Write application logs as OpenTelemetry log records

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** What format should application logs use?

Log format decides how quickly problems can be found across services and whether logs can feed alerts and dashboards. Agreeing standard fields, such as correlation IDs, matters as much as the format.

**Options considered:**

- Structured JSON
- OpenTelemetry log records (chosen)
- Plain text lines

## Decision

We will write application logs as OpenTelemetry log records.

_Add the reasons this answer fits your organization._

## Consequences

- Logs link to traces and work with many back ends.
- It needs OpenTelemetry set up in every service.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/log-format).
