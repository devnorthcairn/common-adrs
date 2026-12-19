# Publish shared packages to Artifactory or Nexus

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Where should we publish and cache shared code packages?

Shared libraries need a private place to live, and caching public packages protects builds from outages and supply chain attacks. A shared registry keeps this consistent.

**Options considered:**

- GitHub Packages
- Azure Artifacts
- Artifactory or Nexus (chosen)
- Public registries only

## Decision

We will publish shared packages to Artifactory or Nexus.

_Add the reasons this answer fits your organization._

## Consequences

- One repository manager covers every package type, with upstream caching.
- We run it or pay for the hosted version.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/package-registry).
