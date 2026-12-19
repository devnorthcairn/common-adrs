# Manage APIs with Kong

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** What should sit in front of our APIs to secure and manage them?

An API gateway centralizes authentication, throttling and monitoring for APIs. Choosing one approach avoids every team solving the same cross-cutting problems differently.

**Options considered:**

- Our cloud provider's API management
- Kong (chosen)
- Apigee
- Ingress controller or reverse proxy
- Each API handles it directly

## Decision

We will manage APIs with Kong.

_Add the reasons this answer fits your organization._

## Consequences

- It runs anywhere and has a large plugin ecosystem.
- We run it ourselves or pay for the managed service.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/api-gateway).
