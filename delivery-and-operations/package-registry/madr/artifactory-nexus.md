---
status: accepted
date: YYYY-MM-DD
---

# Publish shared packages to Artifactory or Nexus

## Context and Problem Statement

Where should we publish and cache shared code packages?

Shared libraries need a private place to live, and caching public packages protects builds from outages and supply chain attacks. A shared registry keeps this consistent.

## Considered Options

* GitHub Packages
* Azure Artifacts
* Artifactory or Nexus
* Public registries only

## Decision Outcome

Chosen option: "Artifactory or Nexus", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because one repository manager covers every package type, with upstream caching
* Bad, because we run it or pay for the hosted version

## Pros and Cons of the Options

### GitHub Packages

* Good, because packages sit next to the code with the same permissions
* Bad, because caching public packages from upstream sources is limited

### Azure Artifacts

* Good, because we get private feeds with upstream caching for public packages
* Bad, because it works best alongside Azure DevOps

### Artifactory or Nexus

* Good, because one repository manager covers every package type, with upstream caching
* Bad, because we run it or pay for the hosted version

### Public registries only

* Good, because there's nothing extra to run
* Bad, because builds depend on public registries, and private packages need another home

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/package-registry).
