# Give each workload its own cloud account for each environment

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we organize cloud accounts or subscriptions?

How cloud accounts or subscriptions are divided sets the boundaries for security, billing and quotas. Changing the structure later means moving resources, so it is worth agreeing early.

**Options considered:**

- One per environment
- One per workload and environment (chosen)
- One per team
- A single shared account

## Decision

We will give each workload its own cloud account for each environment.

_Add the reasons this answer fits your organization._

## Consequences

- We get strong isolation, clear costs and a small blast radius.
- We need automation and a landing zone to manage many accounts.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/cloud-account-structure).
