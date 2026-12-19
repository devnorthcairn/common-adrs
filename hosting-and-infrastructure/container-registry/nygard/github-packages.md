# Store container images in GitHub Container Registry

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Where should we store container images?

Container images need a trusted, available place to live between build and deployment. A shared registry makes scanning, signing and retention policies consistent.

**Options considered:**

- Our cloud provider's registry
- GitHub Container Registry (chosen)
- Docker Hub
- Self-hosted registry

## Decision

We will store container images in GitHub Container Registry.

_Add the reasons this answer fits your organization._

## Consequences

- Images live next to the code and pipelines that build them.
- Pulling into production needs tokens managed outside the cloud.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/container-registry).
