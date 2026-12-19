# Use npm for JavaScript projects

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which package manager should JavaScript projects use?

Using one package manager keeps lockfiles, CI caching and onboarding consistent. Mixing them leads to different dependency trees on different machines.

**Options considered:**

- npm (chosen)
- pnpm
- Yarn
- Bun

## Decision

We will use npm for JavaScript projects.

_Add the reasons this answer fits your organization._

## Consequences

- It comes with Node.js and every tool supports it.
- Installs are slower and use more disk space than the alternatives.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/javascript-package-manager).
