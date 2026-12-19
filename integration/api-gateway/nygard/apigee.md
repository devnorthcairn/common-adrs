# Manage APIs with Apigee

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** What should sit in front of our APIs to secure and manage them?

An API gateway centralizes authentication, throttling and monitoring for APIs. Choosing one approach avoids every team solving the same cross-cutting problems differently.

**Options considered:**

- Our cloud provider's API management
- Kong
- Apigee (chosen)
- Ingress controller or reverse proxy
- Each API handles it directly

## Decision

We will manage APIs with Apigee.

_Add the reasons this answer fits your organization._

## Consequences

- We get full API product management, analytics and monetization.
- It costs more and is more than small estates need.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/api-gateway).
