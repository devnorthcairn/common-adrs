---
status: accepted
date: YYYY-MM-DD
---

# Release with canary deployments

## Context and Problem Statement

How should we release new versions to production?

How a new version reaches production decides the risk of downtime and how quickly a bad release can be undone. Agreeing a default helps teams build the right automation and monitoring.

## Considered Options

* Rolling update
* Blue-green
* Canary
* Scheduled maintenance window

## Decision Outcome

Chosen option: "Canary", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because a small share of users sees the change first, limiting the impact of problems
* Bad, because we need good monitoring and traffic routing to judge each step

## Pros and Cons of the Options

### Rolling update

* Good, because instances are replaced gradually with no extra environment needed
* Bad, because old and new versions run side by side during the release

### Blue-green

* Good, because we switch traffic in one step and can switch back instantly
* Bad, because we need capacity for two full environments during a release

### Canary

* Good, because a small share of users sees the change first, limiting the impact of problems
* Bad, because we need good monitoring and traffic routing to judge each step

### Scheduled maintenance window

* Good, because releases are simple and predictable
* Bad, because users see downtime, and changes wait for the next window

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/deployment-strategy).
