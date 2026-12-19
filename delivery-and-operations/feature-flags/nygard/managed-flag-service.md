# Manage feature flags with a dedicated service

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we turn features on and off without deploying?

Feature flags separate releasing code from turning features on, making releases safer and enabling gradual rollouts. A shared approach keeps flags visible and stops old ones piling up.

**Options considered:**

- A feature flag service (chosen)
- Our cloud provider's configuration service
- An open-source flag server
- Flags in configuration files

## Decision

We will manage feature flags with a dedicated service.

_Add the reasons this answer fits your organization._

## Consequences

- We get targeting, gradual rollouts and audit history.
- It is another subscription, and flags must be cleaned up after use.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/feature-flags).
