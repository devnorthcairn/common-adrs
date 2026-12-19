# Identify records with time-ordered UUIDs or ULIDs

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** What kind of identifiers should our records use?

Identifier format affects database performance, how data can be merged or synchronized, and what identifiers reveal in URLs. Changing it later means migrating every reference.

**Options considered:**

- Auto-incrementing integers
- Random UUIDs
- Time-ordered UUIDs or ULIDs (chosen)
- Natural keys from the data

## Decision

We will identify records with time-ordered UUIDs or ULIDs.

_Add the reasons this answer fits your organization._

## Consequences

- Identifiers are unique anywhere and index efficiently.
- They reveal roughly when a record was created.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/record-identifiers).
