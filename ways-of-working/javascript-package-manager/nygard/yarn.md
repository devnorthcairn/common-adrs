# Use Yarn for JavaScript projects

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which package manager should JavaScript projects use?

Using one package manager keeps lockfiles, CI caching and onboarding consistent. Mixing them leads to different dependency trees on different machines.

**Options considered:**

- npm
- pnpm
- Yarn (chosen)
- Bun

## Decision

We will use Yarn for JavaScript projects.

_Add the reasons this answer fits your organization._

## Consequences

- Workspaces are mature and installs are fast.
- Major versions differ a lot, so teams must agree which one.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/javascript-package-manager).
