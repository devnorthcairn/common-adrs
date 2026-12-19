# Generate API descriptions from the code

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we document our APIs?

API documentation decides how quickly other teams and customers can use an API, and whether it can be checked automatically. The approach also shapes whether APIs are designed before or after they are built.

**Options considered:**

- Write the OpenAPI description first
- Generate OpenAPI from the code (chosen)
- Hand-written guides in a developer portal
- Examples and code comments only

## Decision

We will generate API descriptions from the code.

_Add the reasons this answer fits your organization._

## Consequences

- Documentation always matches what is deployed.
- Design discussions happen after the API is built.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/api-documentation).
