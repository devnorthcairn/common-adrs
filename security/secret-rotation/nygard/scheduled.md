# Rotate secrets and keys on a fixed schedule

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How often should we rotate secrets and keys?

Secrets such as passwords, API keys and connection strings leak through logs, code and people leaving. Rotating them limits how long a leak is useful, but only if applications handle the change.

**Options considered:**

- Automatically, every few days or weeks
- On a fixed schedule, such as every 90 days (chosen)
- Avoid secrets with managed identities
- Only when a secret may be exposed

## Decision

We will rotate secrets and keys on a fixed schedule.

_Add the reasons this answer fits your organization._

## Consequences

- Rotation is predictable and easy to audit.
- Manual rotation is error-prone and can cause outages.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/secret-rotation).
