# Store files in cloud object storage

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Where should applications store uploaded files and documents?

Where files are stored affects cost, performance, backup and who can reach them. Moving large amounts of stored files later is slow, so the choice tends to stick.

**Options considered:**

- Cloud object storage (chosen)
- In the database
- Network file shares
- A document management system

## Decision

We will store files in cloud object storage.

_Add the reasons this answer fits your organization._

## Consequences

- Storage is cheap, durable and scales without limit.
- Access control and links to files need careful design.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/file-storage).
