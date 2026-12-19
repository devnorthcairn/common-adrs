---
status: accepted
date: YYYY-MM-DD
---

# Use short-lived feature branches merged by pull request

## Context and Problem Statement

How should we branch and merge code?

The branching model decides how often work is integrated, how changes are reviewed and how releases are cut. A shared model keeps pipelines and expectations consistent across teams.

## Considered Options

* Trunk-based development
* Short-lived feature branches
* Gitflow
* Release branches

## Decision Outcome

Chosen option: "Short-lived feature branches", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because every change is reviewed before it reaches the main branch
* Bad, because branches that live too long cause painful merges

## Pros and Cons of the Options

### Trunk-based development

* Good, because changes integrate continuously and merge conflicts stay small
* Bad, because we need strong automated tests and feature flags for unfinished work

### Short-lived feature branches

* Good, because every change is reviewed before it reaches the main branch
* Bad, because branches that live too long cause painful merges

### Gitflow

* Good, because planned releases, hotfixes and development work are kept separate
* Bad, because the extra branches slow delivery and suit scheduled releases more than continuous delivery

### Release branches

* Good, because we can support several released versions at once
* Bad, because fixes must be applied to every supported branch

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/branching-strategy).
