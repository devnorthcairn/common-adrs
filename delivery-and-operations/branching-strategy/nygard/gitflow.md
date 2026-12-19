# Use Gitflow for branching

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we branch and merge code?

The branching model decides how often work is integrated, how changes are reviewed and how releases are cut. A shared model keeps pipelines and expectations consistent across teams.

**Options considered:**

- Trunk-based development
- Short-lived feature branches
- Gitflow (chosen)
- Release branches

## Decision

We will use Gitflow for branching.

_Add the reasons this answer fits your organization._

## Consequences

- Planned releases, hotfixes and development work are kept separate.
- The extra branches slow delivery and suit scheduled releases more than continuous delivery.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/branching-strategy).
