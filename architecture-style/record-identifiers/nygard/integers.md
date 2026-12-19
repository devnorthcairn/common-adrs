# Identify records with auto-incrementing integers

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** What kind of identifiers should our records use?

Identifier format affects database performance, how data can be merged or synchronized, and what identifiers reveal in URLs. Changing it later means migrating every reference.

**Options considered:**

- Auto-incrementing integers (chosen)
- Random UUIDs
- Time-ordered UUIDs or ULIDs
- Natural keys from the data

## Decision

We will identify records with auto-incrementing integers.

_Add the reasons this answer fits your organization._

## Consequences

- Identifiers are small, fast to index and easy to read.
- They reveal how many records exist and clash when data is merged.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/record-identifiers).
