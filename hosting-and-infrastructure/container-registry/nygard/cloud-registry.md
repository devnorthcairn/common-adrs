# Store container images in our cloud provider's registry

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Where should we store container images?

Container images need a trusted, available place to live between build and deployment. A shared registry makes scanning, signing and retention policies consistent.

**Options considered:**

- Our cloud provider's registry (chosen)
- GitHub Container Registry
- Docker Hub
- Self-hosted registry

## Decision

We will store container images in our cloud provider's registry.

_Add the reasons this answer fits your organization._

## Consequences

- Images sit close to where they run, with native access control.
- Workloads on other platforms need extra credentials to pull images.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/container-registry).
