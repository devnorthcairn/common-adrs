# Use trunk-based development

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we branch and merge code?

The branching model decides how often work is integrated, how changes are reviewed and how releases are cut. A shared model keeps pipelines and expectations consistent across teams.

**Options considered:**

- Trunk-based development (chosen)
- Short-lived feature branches
- Gitflow
- Release branches

## Decision

We will use trunk-based development.

_Add the reasons this answer fits your organization._

## Consequences

- Changes integrate continuously and merge conflicts stay small.
- We need strong automated tests and feature flags for unfinished work.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/branching-strategy).
