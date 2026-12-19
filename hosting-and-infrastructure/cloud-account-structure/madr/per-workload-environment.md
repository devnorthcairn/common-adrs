---
status: accepted
date: YYYY-MM-DD
---

# Give each workload its own cloud account for each environment

## Context and Problem Statement

How should we organize cloud accounts or subscriptions?

How cloud accounts or subscriptions are divided sets the boundaries for security, billing and quotas. Changing the structure later means moving resources, so it is worth agreeing early.

## Considered Options

* One per environment
* One per workload and environment
* One per team
* A single shared account

## Decision Outcome

Chosen option: "One per workload and environment", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because we get strong isolation, clear costs and a small blast radius
* Bad, because we need automation and a landing zone to manage many accounts

## Pros and Cons of the Options

### One per environment

* Good, because production is isolated from development and test
* Bad, because teams share accounts, so their costs and permissions mix

### One per workload and environment

* Good, because we get strong isolation, clear costs and a small blast radius
* Bad, because we need automation and a landing zone to manage many accounts

### One per team

* Good, because teams have autonomy and clear ownership of costs
* Bad, because production and non-production may share an account unless split further

### A single shared account

* Good, because it is simple to start with and manage
* Bad, because permissions, costs and incidents are hard to separate as we grow

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/cloud-account-structure).
