# Store container images in a self-hosted registry

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Where should we store container images?

Container images need a trusted, available place to live between build and deployment. A shared registry makes scanning, signing and retention policies consistent.

**Options considered:**

- Our cloud provider's registry
- GitHub Container Registry
- Docker Hub
- Self-hosted registry (chosen)

## Decision

We will store container images in a self-hosted registry.

_Add the reasons this answer fits your organization._

## Consequences

- We control storage, scanning and replication.
- We own its availability, which every deployment depends on.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/container-registry).
