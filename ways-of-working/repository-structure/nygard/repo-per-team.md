# Give each team its own repository

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should code be split across repositories?

Repository structure affects how code is shared, how builds run and how ownership works. Changing it later is disruptive, so it is worth agreeing early.

**Options considered:**

- One repository for everything
- One repository per service or app
- One repository per team (chosen)

## Decision

We will give each team its own repository.

_Add the reasons this answer fits your organization._

## Consequences

- Teams control their own code and workflows.
- Shared code between teams needs packaging.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/repository-structure).
