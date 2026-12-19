# Give each team its own cloud account

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we organize cloud accounts or subscriptions?

How cloud accounts or subscriptions are divided sets the boundaries for security, billing and quotas. Changing the structure later means moving resources, so it is worth agreeing early.

**Options considered:**

- One per environment
- One per workload and environment
- One per team (chosen)
- A single shared account

## Decision

We will give each team its own cloud account.

_Add the reasons this answer fits your organization._

## Consequences

- Teams have autonomy and clear ownership of costs.
- Production and non-production may share an account unless split further.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/cloud-account-structure).
