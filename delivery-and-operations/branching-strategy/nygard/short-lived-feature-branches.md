# Use short-lived feature branches merged by pull request

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we branch and merge code?

The branching model decides how often work is integrated, how changes are reviewed and how releases are cut. A shared model keeps pipelines and expectations consistent across teams.

**Options considered:**

- Trunk-based development
- Short-lived feature branches (chosen)
- Gitflow
- Release branches

## Decision

We will use short-lived feature branches merged by pull request.

_Add the reasons this answer fits your organization._

## Consequences

- Every change is reviewed before it reaches the main branch.
- Branches that live too long cause painful merges.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/branching-strategy).
