# Identify records with random UUIDs

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** What kind of identifiers should our records use?

Identifier format affects database performance, how data can be merged or synchronized, and what identifiers reveal in URLs. Changing it later means migrating every reference.

**Options considered:**

- Auto-incrementing integers
- Random UUIDs (chosen)
- Time-ordered UUIDs or ULIDs
- Natural keys from the data

## Decision

We will identify records with random UUIDs.

_Add the reasons this answer fits your organization._

## Consequences

- Identifiers can be created anywhere without clashing.
- Random values index less efficiently and are hard to read.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/record-identifiers).
