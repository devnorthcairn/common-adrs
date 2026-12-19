# Keep each service or app in its own repository

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should code be split across repositories?

Repository structure affects how code is shared, how builds run and how ownership works. Changing it later is disruptive, so it is worth agreeing early.

**Options considered:**

- One repository for everything
- One repository per service or app (chosen)
- One repository per team

## Decision

We will keep each service or app in its own repository.

_Add the reasons this answer fits your organization._

## Consequences

- Ownership, permissions and pipelines are clear and independent.
- Changes across services need coordinated pull requests.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/repository-structure).
