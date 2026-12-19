# Use Bun for JavaScript projects

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which package manager should JavaScript projects use?

Using one package manager keeps lockfiles, CI caching and onboarding consistent. Mixing them leads to different dependency trees on different machines.

**Options considered:**

- npm
- pnpm
- Yarn
- Bun (chosen)

## Decision

We will use Bun for JavaScript projects.

_Add the reasons this answer fits your organization._

## Consequences

- Installs and scripts are very fast.
- It is newer, and some tools and hosts support it less well.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/javascript-package-manager).
