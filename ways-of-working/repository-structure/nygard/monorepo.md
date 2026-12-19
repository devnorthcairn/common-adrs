# Keep all code in a single repository

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should code be split across repositories?

Repository structure affects how code is shared, how builds run and how ownership works. Changing it later is disruptive, so it is worth agreeing early.

**Options considered:**

- One repository for everything (chosen)
- One repository per service or app
- One repository per team

## Decision

We will keep all code in a single repository.

_Add the reasons this answer fits your organization._

## Consequences

- Cross-cutting changes are atomic and code sharing is easy.
- Builds and permissions need tooling to scale.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/repository-structure).
