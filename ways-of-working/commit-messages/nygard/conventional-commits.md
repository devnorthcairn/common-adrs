# Write commit messages using Conventional Commits

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we write commit messages?

Commit history is how teams later find out what changed and why. A shared convention makes history searchable and can drive release notes and versioning.

**Options considered:**

- Conventional Commits (chosen)
- A summary with a work item reference
- Squash merges using the pull request title
- A clear summary line, no fixed format

## Decision

We will write commit messages using Conventional Commits.

_Add the reasons this answer fits your organization._

## Consequences

- Changelogs and version numbers can be generated automatically.
- Everyone must learn the format, and it needs checking in CI.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/commit-messages).
