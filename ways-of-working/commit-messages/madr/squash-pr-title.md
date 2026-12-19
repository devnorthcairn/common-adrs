---
status: accepted
date: YYYY-MM-DD
---

# Squash merges and use the pull request title as the message

## Context and Problem Statement

How should we write commit messages?

Commit history is how teams later find out what changed and why. A shared convention makes history searchable and can drive release notes and versioning.

## Considered Options

* Conventional Commits
* A summary with a work item reference
* Squash merges using the pull request title
* A clear summary line, no fixed format

## Decision Outcome

Chosen option: "Squash merges using the pull request title", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because history has one clear entry per change
* Bad, because detail from individual commits is lost from the main branch

## Pros and Cons of the Options

### Conventional Commits

* Good, because changelogs and version numbers can be generated automatically
* Bad, because everyone must learn the format, and it needs checking in CI

### A summary with a work item reference

* Good, because every change traces back to why it was made
* Bad, because commits without a work item need a convention too

### Squash merges using the pull request title

* Good, because history has one clear entry per change
* Bad, because detail from individual commits is lost from the main branch

### A clear summary line, no fixed format

* Good, because there is nothing to learn or enforce
* Bad, because messages vary, and history is harder to scan or automate

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/commit-messages).
