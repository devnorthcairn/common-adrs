# Store container images on Docker Hub

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Where should we store container images?

Container images need a trusted, available place to live between build and deployment. A shared registry makes scanning, signing and retention policies consistent.

**Options considered:**

- Our cloud provider's registry
- GitHub Container Registry
- Docker Hub (chosen)
- Self-hosted registry

## Decision

We will store container images on Docker Hub.

_Add the reasons this answer fits your organization._

## Consequences

- It is widely supported and easy to start with.
- Pull limits and plan pricing apply.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/container-registry).
