# Manage feature flags in application configuration

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we turn features on and off without deploying?

Feature flags separate releasing code from turning features on, making releases safer and enabling gradual rollouts. A shared approach keeps flags visible and stops old ones piling up.

**Options considered:**

- A feature flag service
- Our cloud provider's configuration service
- An open-source flag server
- Flags in configuration files (chosen)

## Decision

We will manage feature flags in application configuration.

_Add the reasons this answer fits your organization._

## Consequences

- It is simple, with nothing extra to run.
- Changing a flag means a redeploy or restart.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/feature-flags).
