# Use public package registries only

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Where should we publish and cache shared code packages?

Shared libraries need a private place to live, and caching public packages protects builds from outages and supply chain attacks. A shared registry keeps this consistent.

**Options considered:**

- GitHub Packages
- Azure Artifacts
- Artifactory or Nexus
- Public registries only (chosen)

## Decision

We will use public package registries only.

_Add the reasons this answer fits your organization._

## Consequences

- There's nothing extra to run.
- Builds depend on public registries, and private packages need another home.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/package-registry).
