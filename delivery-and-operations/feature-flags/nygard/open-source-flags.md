# Manage feature flags with an open-source flag server

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we turn features on and off without deploying?

Feature flags separate releasing code from turning features on, making releases safer and enabling gradual rollouts. A shared approach keeps flags visible and stops old ones piling up.

**Options considered:**

- A feature flag service
- Our cloud provider's configuration service
- An open-source flag server (chosen)
- Flags in configuration files

## Decision

We will manage feature flags with an open-source flag server.

_Add the reasons this answer fits your organization._

## Consequences

- We avoid license fees and keep data in-house.
- We run and secure the server ourselves.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/feature-flags).
