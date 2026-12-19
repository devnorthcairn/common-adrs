# Use pnpm for JavaScript projects

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which package manager should JavaScript projects use?

Using one package manager keeps lockfiles, CI caching and onboarding consistent. Mixing them leads to different dependency trees on different machines.

**Options considered:**

- npm
- pnpm (chosen)
- Yarn
- Bun

## Decision

We will use pnpm for JavaScript projects.

_Add the reasons this answer fits your organization._

## Consequences

- Installs are fast and disk-efficient, and workspaces are well supported.
- Its strict dependency layout can break packages that rely on loose access.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/javascript-package-manager).
