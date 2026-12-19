# Let each API handle security and throttling itself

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
- Ingress controller or reverse proxy
- Each API handles it directly (chosen)

## Decision

We will let each API handle security and throttling itself.

_Add the reasons this answer fits your organization._

## Consequences

- There's no extra component in the request path.
- Each team re-implements the same controls, inconsistently.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/api-gateway).
