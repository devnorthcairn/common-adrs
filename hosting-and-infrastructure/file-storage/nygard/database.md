# Store files in the database alongside other data

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Where should applications store uploaded files and documents?

Where files are stored affects cost, performance, backup and who can reach them. Moving large amounts of stored files later is slow, so the choice tends to stick.

**Options considered:**

- Cloud object storage
- In the database (chosen)
- Network file shares
- A document management system

## Decision

We will store files in the database alongside other data.

_Add the reasons this answer fits your organization._

## Consequences

- Files are backed up and secured with the rest of the data.
- The database grows quickly and becomes slower and costlier.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/file-storage).
