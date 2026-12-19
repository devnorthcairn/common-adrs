# Evolve APIs without breaking changes

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we version APIs that others depend on?

Consumers rely on APIs behaving the same over time. A versioning rule tells teams how to make changes safely and tells consumers what to expect.

**Options considered:**

- Version in the URL
- Version in a header
- Evolve without breaking changes (chosen)
- Date-based versions

## Decision

We will evolve APIs without breaking changes.

_Add the reasons this answer fits your organization._

## Consequences

- Clients rarely need to migrate.
- Old fields and behavior must be kept, sometimes for a long time.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/api-versioning).
