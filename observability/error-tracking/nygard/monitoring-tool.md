# Capture application errors in our monitoring tool

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we capture and triage application errors?

Errors users hit should reach the team that can fix them, with enough detail to act. A shared approach makes errors visible and triage consistent across products.

**Options considered:**

- Sentry
- Our monitoring tool's error tracking (chosen)
- Error logs and alert rules

## Decision

We will capture application errors in our monitoring tool.

_Add the reasons this answer fits your organization._

## Consequences

- Errors sit alongside logs, traces and metrics.
- Grouping and triage workflows are less focused than dedicated tools.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/error-tracking).
