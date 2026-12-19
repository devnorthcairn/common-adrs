# Use a single shared cloud account

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we organize cloud accounts or subscriptions?

How cloud accounts or subscriptions are divided sets the boundaries for security, billing and quotas. Changing the structure later means moving resources, so it is worth agreeing early.

**Options considered:**

- One per environment
- One per workload and environment
- One per team
- A single shared account (chosen)

## Decision

We will use a single shared cloud account.

_Add the reasons this answer fits your organization._

## Consequences

- It is simple to start with and manage.
- Permissions, costs and incidents are hard to separate as we grow.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/cloud-account-structure).
