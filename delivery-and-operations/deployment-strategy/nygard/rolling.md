# Release with rolling updates

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we release new versions to production?

How a new version reaches production decides the risk of downtime and how quickly a bad release can be undone. Agreeing a default helps teams build the right automation and monitoring.

**Options considered:**

- Rolling update (chosen)
- Blue-green
- Canary
- Scheduled maintenance window

## Decision

We will release with rolling updates.

_Add the reasons this answer fits your organization._

## Consequences

- Instances are replaced gradually with no extra environment needed.
- Old and new versions run side by side during the release.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/deployment-strategy).
