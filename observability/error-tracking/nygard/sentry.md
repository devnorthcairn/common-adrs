# Capture and triage application errors with Sentry

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we capture and triage application errors?

Errors users hit should reach the team that can fix them, with enough detail to act. A shared approach makes errors visible and triage consistent across products.

**Options considered:**

- Sentry (chosen)
- Our monitoring tool's error tracking
- Error logs and alert rules

## Decision

We will capture and triage application errors with Sentry.

_Add the reasons this answer fits your organization._

## Consequences

- Errors are grouped with stack traces, releases and affected users.
- It is another tool and bill alongside general monitoring.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/error-tracking).
