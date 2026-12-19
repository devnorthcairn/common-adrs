# Expose APIs through an ingress controller or reverse proxy

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** What should sit in front of our APIs to secure and manage them?

An API gateway centralizes authentication, throttling and monitoring for APIs. Choosing one approach avoids every team solving the same cross-cutting problems differently.

**Options considered:**

- Our cloud provider's API management
- Kong
- Apigee
- Ingress controller or reverse proxy (chosen)
- Each API handles it directly

## Decision

We will expose APIs through an ingress controller or reverse proxy.

_Add the reasons this answer fits your organization._

## Consequences

- It is simple and cheap for routing and TLS.
- Keys, quotas and a developer portal must be built or bought separately.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/api-gateway).
