# Store files on network file shares

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Where should applications store uploaded files and documents?

Where files are stored affects cost, performance, backup and who can reach them. Moving large amounts of stored files later is slow, so the choice tends to stick.

**Options considered:**

- Cloud object storage
- In the database
- Network file shares (chosen)
- A document management system

## Decision

We will store files on network file shares.

_Add the reasons this answer fits your organization._

## Consequences

- Existing tools and people can open files directly.
- Shares are harder to scale and secure for applications.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/file-storage).
