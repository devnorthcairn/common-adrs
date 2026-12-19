# Organize cloud accounts by environment

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we organize cloud accounts or subscriptions?

How cloud accounts or subscriptions are divided sets the boundaries for security, billing and quotas. Changing the structure later means moving resources, so it is worth agreeing early.

**Options considered:**

- One per environment (chosen)
- One per workload and environment
- One per team
- A single shared account

## Decision

We will organize cloud accounts by environment.

_Add the reasons this answer fits your organization._

## Consequences

- Production is isolated from development and test.
- Teams share accounts, so their costs and permissions mix.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/cloud-account-structure).
