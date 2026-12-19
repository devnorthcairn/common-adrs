# Store files in a document management system

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Where should applications store uploaded files and documents?

Where files are stored affects cost, performance, backup and who can reach them. Moving large amounts of stored files later is slow, so the choice tends to stick.

**Options considered:**

- Cloud object storage
- In the database
- Network file shares
- A document management system (chosen)

## Decision

We will store files in a document management system.

_Add the reasons this answer fits your organization._

## Consequences

- Versioning, retention and permissions come built in.
- Applications depend on its APIs and licensing.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/file-storage).
