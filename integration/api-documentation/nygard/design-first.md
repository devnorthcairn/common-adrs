# Write each API's OpenAPI description before building it

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we document our APIs?

API documentation decides how quickly other teams and customers can use an API, and whether it can be checked automatically. The approach also shapes whether APIs are designed before or after they are built.

**Options considered:**

- Write the OpenAPI description first (chosen)
- Generate OpenAPI from the code
- Hand-written guides in a developer portal
- Examples and code comments only

## Decision

We will write each API's OpenAPI description before building it.

_Add the reasons this answer fits your organization._

## Consequences

- Consumers can review and build against the API early.
- The description and the code need checks to stay in step.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/api-documentation).
