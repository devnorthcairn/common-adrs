---
status: accepted
date: YYYY-MM-DD
---

# Configure applications from a central configuration service

## Context and Problem Statement

Where should applications get their configuration?

Configuration that differs between environments needs a clear home, kept separate from secrets. A shared approach makes settings easy to find, change and audit.

## Considered Options

* Environment variables set by the platform
* A central configuration service
* Configuration files in the repository
* Kubernetes ConfigMaps

## Decision Outcome

Chosen option: "A central configuration service", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because settings are managed in one place and can change without redeploying
* Bad, because applications depend on the service at start-up

## Pros and Cons of the Options

### Environment variables set by the platform

* Good, because it is simple and works everywhere
* Bad, because changes usually need a restart, and values are scattered across services

### A central configuration service

* Good, because settings are managed in one place and can change without redeploying
* Bad, because applications depend on the service at start-up

### Configuration files in the repository

* Good, because changes are versioned and reviewed like code
* Bad, because every change needs a deployment, and secrets must be kept out

### Kubernetes ConfigMaps

* Good, because configuration is managed alongside deployments
* Bad, because it only applies to workloads on Kubernetes

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/application-configuration).
