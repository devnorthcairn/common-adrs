# Host source code in Azure Repos

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Where should we host source code?

Source control is where code, reviews and history live, and it anchors pipelines and access control. One platform keeps permissions, audits and developer workflows consistent.

**Options considered:**

- GitHub
- GitLab
- Azure Repos (chosen)
- Bitbucket

## Decision

We will host source code in Azure Repos.

_Add the reasons this answer fits your organization._

## Consequences

- Code sits alongside Azure Boards and Azure Pipelines.
- Fewer third-party tools and integrations target it than GitHub.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/source-control).
