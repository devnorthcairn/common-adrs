# Configure applications through environment variables

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Where should applications get their configuration?

Configuration that differs between environments needs a clear home, kept separate from secrets. A shared approach makes settings easy to find, change and audit.

**Options considered:**

- Environment variables set by the platform (chosen)
- A central configuration service
- Configuration files in the repository
- Kubernetes ConfigMaps

## Decision

We will configure applications through environment variables.

_Add the reasons this answer fits your organization._

## Consequences

- It is simple and works everywhere.
- Changes usually need a restart, and values are scattered across services.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/application-configuration).
