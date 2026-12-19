---
status: accepted
date: YYYY-MM-DD
---

# Use short-lived preview environments for each change before production

## Context and Problem Statement

Which environments should changes pass through before production?

The environments a change passes through decide how it is tested, who can see it before release and how much infrastructure must be maintained. A shared pattern keeps pipelines and expectations consistent across teams.

## Considered Options

* Development, test and production
* Development, staging and production
* Short-lived preview environments and production
* Production only, with feature flags

## Decision Outcome

Chosen option: "Short-lived preview environments and production", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because every change gets its own environment for review and testing
* Bad, because we need fully automated provisioning and clean-up to control cost

## Pros and Cons of the Options

### Development, test and production

* Good, because changes are tested away from production before release
* Bad, because we pay for and maintain three long-lived environments

### Development, staging and production

* Good, because staging mirrors production closely, so releases are rehearsed first
* Bad, because keeping staging close to production takes ongoing effort and cost

### Short-lived preview environments and production

* Good, because every change gets its own environment for review and testing
* Bad, because we need fully automated provisioning and clean-up to control cost

### Production only, with feature flags

* Good, because changes reach users quickly and we test with real conditions
* Bad, because we need strong automated tests, flags and fast rollback

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/environments).
