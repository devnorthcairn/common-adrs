---
status: accepted
date: YYYY-MM-DD
---

# Manage feature flags with our cloud provider's configuration service

## Context and Problem Statement

How should we turn features on and off without deploying?

Feature flags separate releasing code from turning features on, making releases safer and enabling gradual rollouts. A shared approach keeps flags visible and stops old ones piling up.

## Considered Options

* A feature flag service
* Our cloud provider's configuration service
* An open-source flag server
* Flags in configuration files

## Decision Outcome

Chosen option: "Our cloud provider's configuration service", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because flags sit alongside other configuration with native access control
* Bad, because targeting and experimentation features are basic

## Pros and Cons of the Options

### A feature flag service

* Good, because we get targeting, gradual rollouts and audit history
* Bad, because it is another subscription, and flags must be cleaned up after use

### Our cloud provider's configuration service

* Good, because flags sit alongside other configuration with native access control
* Bad, because targeting and experimentation features are basic

### An open-source flag server

* Good, because we avoid license fees and keep data in-house
* Bad, because we run and secure the server ourselves

### Flags in configuration files

* Good, because it is simple, with nothing extra to run
* Bad, because changing a flag means a redeploy or restart

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/feature-flags).
