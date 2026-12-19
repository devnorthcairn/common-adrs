# Keep application configuration in files in the repository

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Where should applications get their configuration?

Configuration that differs between environments needs a clear home, kept separate from secrets. A shared approach makes settings easy to find, change and audit.

**Options considered:**

- Environment variables set by the platform
- A central configuration service
- Configuration files in the repository (chosen)
- Kubernetes ConfigMaps

## Decision

We will keep application configuration in files in the repository.

_Add the reasons this answer fits your organization._

## Consequences

- Changes are versioned and reviewed like code.
- Every change needs a deployment, and secrets must be kept out.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/application-configuration).
