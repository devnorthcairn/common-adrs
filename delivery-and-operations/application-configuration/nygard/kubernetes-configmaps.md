# Configure applications with Kubernetes ConfigMaps

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Where should applications get their configuration?

Configuration that differs between environments needs a clear home, kept separate from secrets. A shared approach makes settings easy to find, change and audit.

**Options considered:**

- Environment variables set by the platform
- A central configuration service
- Configuration files in the repository
- Kubernetes ConfigMaps (chosen)

## Decision

We will configure applications with Kubernetes ConfigMaps.

_Add the reasons this answer fits your organization._

## Consequences

- Configuration is managed alongside deployments.
- It only applies to workloads on Kubernetes.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/application-configuration).
