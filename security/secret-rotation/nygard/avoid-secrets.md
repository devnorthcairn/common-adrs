# Avoid long-lived secrets by using managed identities wherever possible

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How often should we rotate secrets and keys?

Secrets such as passwords, API keys and connection strings leak through logs, code and people leaving. Rotating them limits how long a leak is useful, but only if applications handle the change.

**Options considered:**

- Automatically, every few days or weeks
- On a fixed schedule, such as every 90 days
- Avoid secrets with managed identities (chosen)
- Only when a secret may be exposed

## Decision

We will avoid long-lived secrets by using managed identities wherever possible.

_Add the reasons this answer fits your organization._

## Consequences

- There is little left to rotate or leak.
- Not every service or tool supports managed identities.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/secret-rotation).
