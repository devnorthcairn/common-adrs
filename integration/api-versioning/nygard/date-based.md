# Version APIs with release dates

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we version APIs that others depend on?

Consumers rely on APIs behaving the same over time. A versioning rule tells teams how to make changes safely and tells consumers what to expect.

**Options considered:**

- Version in the URL
- Version in a header
- Evolve without breaking changes
- Date-based versions (chosen)

## Decision

We will version APIs with release dates.

_Add the reasons this answer fits your organization._

## Consequences

- Clients pin to a date and upgrade when ready.
- Many dated versions can be active at once.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/api-versioning).
