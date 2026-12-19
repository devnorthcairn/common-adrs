---
status: accepted
date: YYYY-MM-DD
---

# Use GitHub Actions for CI/CD

## Context and Problem Statement

Which tool should build, test and deploy our code?

Automated build, test and deployment makes releases repeatable and reduces manual errors. One CI/CD tool lets teams share templates, security controls and expertise.

## Considered Options

* GitHub Actions
* GitLab CI/CD
* Azure Pipelines
* Jenkins
* CircleCI

## Decision Outcome

Chosen option: "GitHub Actions", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because pipelines live next to the code, with a large library of reusable actions
* Bad, because third-party actions need reviewing and pinning to keep the supply chain safe

## Pros and Cons of the Options

### GitHub Actions

* Good, because pipelines live next to the code, with a large library of reusable actions
* Bad, because third-party actions need reviewing and pinning to keep the supply chain safe

### GitLab CI/CD

* Good, because pipelines, environments and security scans are built into GitLab
* Bad, because it works best when code is also hosted in GitLab

### Azure Pipelines

* Good, because we get mature release pipelines with approvals and Azure integration
* Bad, because YAML and classic pipelines differ, which can confuse teams

### Jenkins

* Good, because we get almost unlimited flexibility from a self-hosted tool
* Bad, because we own its servers, plugins, upgrades and security

### CircleCI

* Good, because we get fast, hosted pipelines that work with several source control platforms
* Bad, because it is another vendor and bill alongside source control

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/ci-cd).
