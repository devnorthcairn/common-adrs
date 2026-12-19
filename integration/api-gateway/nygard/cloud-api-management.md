# Manage APIs with our cloud provider's API gateway

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** What should sit in front of our APIs to secure and manage them?

An API gateway centralizes authentication, throttling and monitoring for APIs. Choosing one approach avoids every team solving the same cross-cutting problems differently.

**Options considered:**

- Our cloud provider's API management (chosen)
- Kong
- Apigee
- Ingress controller or reverse proxy
- Each API handles it directly

## Decision

We will manage APIs with our cloud provider's API gateway.

_Add the reasons this answer fits your organization._

## Consequences

- We get managed policies, keys, throttling and a developer portal.
- Some tiers are expensive, and configuration ties us to the provider.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/api-gateway).
