# Cut release branches from the main branch

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we branch and merge code?

The branching model decides how often work is integrated, how changes are reviewed and how releases are cut. A shared model keeps pipelines and expectations consistent across teams.

**Options considered:**

- Trunk-based development
- Short-lived feature branches
- Gitflow
- Release branches (chosen)

## Decision

We will cut release branches from the main branch.

_Add the reasons this answer fits your organization._

## Consequences

- We can support several released versions at once.
- Fixes must be applied to every supported branch.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/branching-strategy).
