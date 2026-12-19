# Configure applications from a central configuration service

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Where should applications get their configuration?

Configuration that differs between environments needs a clear home, kept separate from secrets. A shared approach makes settings easy to find, change and audit.

**Options considered:**

- Environment variables set by the platform
- A central configuration service (chosen)
- Configuration files in the repository
- Kubernetes ConfigMaps

## Decision

We will configure applications from a central configuration service.

_Add the reasons this answer fits your organization._

## Consequences

- Settings are managed in one place and can change without redeploying.
- Applications depend on the service at start-up.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/application-configuration).
