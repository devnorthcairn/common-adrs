---
status: accepted
date: YYYY-MM-DD
---

# Use pnpm for JavaScript projects

## Context and Problem Statement

Which package manager should JavaScript projects use?

Using one package manager keeps lockfiles, CI caching and onboarding consistent. Mixing them leads to different dependency trees on different machines.

## Considered Options

* npm
* pnpm
* Yarn
* Bun

## Decision Outcome

Chosen option: "pnpm", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because installs are fast and disk-efficient, and workspaces are well supported
* Bad, because its strict dependency layout can break packages that rely on loose access

## Pros and Cons of the Options

### npm

* Good, because it comes with Node.js and every tool supports it
* Bad, because installs are slower and use more disk space than the alternatives

### pnpm

* Good, because installs are fast and disk-efficient, and workspaces are well supported
* Bad, because its strict dependency layout can break packages that rely on loose access

### Yarn

* Good, because workspaces are mature and installs are fast
* Bad, because major versions differ a lot, so teams must agree which one

### Bun

* Good, because installs and scripts are very fast
* Bad, because it is newer, and some tools and hosts support it less well

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/javascript-package-manager).
