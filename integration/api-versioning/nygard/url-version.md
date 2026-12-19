# Version APIs in the URL path

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we version APIs that others depend on?

Consumers rely on APIs behaving the same over time. A versioning rule tells teams how to make changes safely and tells consumers what to expect.

**Options considered:**

- Version in the URL (chosen)
- Version in a header
- Evolve without breaking changes
- Date-based versions

## Decision

We will version APIs in the URL path.

_Add the reasons this answer fits your organization._

## Consequences

- The version is obvious and easy to route.
- Each breaking change creates a parallel set of endpoints to maintain.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/api-versioning).
