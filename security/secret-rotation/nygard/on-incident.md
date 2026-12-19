# Rotate secrets and keys only when they may have been exposed

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How often should we rotate secrets and keys?

Secrets such as passwords, API keys and connection strings leak through logs, code and people leaving. Rotating them limits how long a leak is useful, but only if applications handle the change.

**Options considered:**

- Automatically, every few days or weeks
- On a fixed schedule, such as every 90 days
- Avoid secrets with managed identities
- Only when a secret may be exposed (chosen)

## Decision

We will rotate secrets and keys only when they may have been exposed.

_Add the reasons this answer fits your organization._

## Consequences

- There is no routine rotation work.
- Leaks that go unnoticed leave secrets usable indefinitely.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/secret-rotation).
