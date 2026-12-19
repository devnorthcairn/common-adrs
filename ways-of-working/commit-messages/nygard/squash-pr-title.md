# Squash merges and use the pull request title as the message

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we write commit messages?

Commit history is how teams later find out what changed and why. A shared convention makes history searchable and can drive release notes and versioning.

**Options considered:**

- Conventional Commits
- A summary with a work item reference
- Squash merges using the pull request title (chosen)
- A clear summary line, no fixed format

## Decision

We will squash merges and use the pull request title as the message.

_Add the reasons this answer fits your organization._

## Consequences

- History has one clear entry per change.
- Detail from individual commits is lost from the main branch.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/commit-messages).
