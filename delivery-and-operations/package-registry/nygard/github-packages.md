# Publish shared packages to GitHub Packages

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Where should we publish and cache shared code packages?

Shared libraries need a private place to live, and caching public packages protects builds from outages and supply chain attacks. A shared registry keeps this consistent.

**Options considered:**

- GitHub Packages (chosen)
- Azure Artifacts
- Artifactory or Nexus
- Public registries only

## Decision

We will publish shared packages to GitHub Packages.

_Add the reasons this answer fits your organization._

## Consequences

- Packages sit next to the code with the same permissions.
- Caching public packages from upstream sources is limited.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/package-registry).
