# Rotate secrets and keys automatically every few days or weeks

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How often should we rotate secrets and keys?

Secrets such as passwords, API keys and connection strings leak through logs, code and people leaving. Rotating them limits how long a leak is useful, but only if applications handle the change.

**Options considered:**

- Automatically, every few days or weeks (chosen)
- On a fixed schedule, such as every 90 days
- Avoid secrets with managed identities
- Only when a secret may be exposed

## Decision

We will rotate secrets and keys automatically every few days or weeks.

_Add the reasons this answer fits your organization._

## Consequences

- A leaked secret stops working quickly.
- Every application must pick up new secrets without a restart or release.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/secret-rotation).
