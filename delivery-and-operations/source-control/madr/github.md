---
status: accepted
date: YYYY-MM-DD
---

# Host source code on GitHub

## Context and Problem Statement

Where should we host source code?

Source control is where code, reviews and history live, and it anchors pipelines and access control. One platform keeps permissions, audits and developer workflows consistent.

## Considered Options

* GitHub
* GitLab
* Azure Repos
* Bitbucket

## Decision Outcome

Chosen option: "GitHub", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because we get the largest ecosystem of integrations, actions and developer familiarity
* Bad, because advanced security features need GitHub Advanced Security licenses

## Pros and Cons of the Options

### GitHub

* Good, because we get the largest ecosystem of integrations, actions and developer familiarity
* Bad, because advanced security features need GitHub Advanced Security licenses

### GitLab

* Good, because source control, CI/CD and security scanning live in one product
* Bad, because its marketplace of third-party integrations is smaller than GitHub's

### Azure Repos

* Good, because code sits alongside Azure Boards and Azure Pipelines
* Bad, because fewer third-party tools and integrations target it than GitHub

### Bitbucket

* Good, because code integrates closely with Jira and other Atlassian tools
* Bad, because its CI/CD and integration ecosystem is smaller than the alternatives

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/source-control).
