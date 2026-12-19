# Identify records with natural keys from the data

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** What kind of identifiers should our records use?

Identifier format affects database performance, how data can be merged or synchronized, and what identifiers reveal in URLs. Changing it later means migrating every reference.

**Options considered:**

- Auto-incrementing integers
- Random UUIDs
- Time-ordered UUIDs or ULIDs
- Natural keys from the data (chosen)

## Decision

We will identify records with natural keys from the data.

_Add the reasons this answer fits your organization._

## Consequences

- Identifiers mean something to people.
- Real-world values change, and changing a key ripples through related data.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/record-identifiers).
