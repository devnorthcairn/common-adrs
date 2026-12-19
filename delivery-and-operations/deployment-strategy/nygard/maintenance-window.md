# Release during scheduled maintenance windows

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we release new versions to production?

How a new version reaches production decides the risk of downtime and how quickly a bad release can be undone. Agreeing a default helps teams build the right automation and monitoring.

**Options considered:**

- Rolling update
- Blue-green
- Canary
- Scheduled maintenance window (chosen)

## Decision

We will release during scheduled maintenance windows.

_Add the reasons this answer fits your organization._

## Consequences

- Releases are simple and predictable.
- Users see downtime, and changes wait for the next window.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/deployment-strategy).
