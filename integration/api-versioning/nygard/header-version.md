# Version APIs through a request header

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we version APIs that others depend on?

Consumers rely on APIs behaving the same over time. A versioning rule tells teams how to make changes safely and tells consumers what to expect.

**Options considered:**

- Version in the URL
- Version in a header (chosen)
- Evolve without breaking changes
- Date-based versions

## Decision

We will version APIs through a request header.

_Add the reasons this answer fits your organization._

## Consequences

- URLs stay stable while versions change.
- Versions are less visible and harder to test in a browser.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/api-versioning).
