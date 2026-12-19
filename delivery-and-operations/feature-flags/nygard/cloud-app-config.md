# Manage feature flags with our cloud provider's configuration service

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we turn features on and off without deploying?

Feature flags separate releasing code from turning features on, making releases safer and enabling gradual rollouts. A shared approach keeps flags visible and stops old ones piling up.

**Options considered:**

- A feature flag service
- Our cloud provider's configuration service (chosen)
- An open-source flag server
- Flags in configuration files

## Decision

We will manage feature flags with our cloud provider's configuration service.

_Add the reasons this answer fits your organization._

## Consequences

- Flags sit alongside other configuration with native access control.
- Targeting and experimentation features are basic.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/feature-flags).
