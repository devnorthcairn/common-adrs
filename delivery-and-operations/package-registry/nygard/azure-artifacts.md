# Publish shared packages to Azure Artifacts

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Where should we publish and cache shared code packages?

Shared libraries need a private place to live, and caching public packages protects builds from outages and supply chain attacks. A shared registry keeps this consistent.

**Options considered:**

- GitHub Packages
- Azure Artifacts (chosen)
- Artifactory or Nexus
- Public registries only

## Decision

We will publish shared packages to Azure Artifacts.

_Add the reasons this answer fits your organization._

## Consequences

- We get private feeds with upstream caching for public packages.
- It works best alongside Azure DevOps.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/package-registry).
