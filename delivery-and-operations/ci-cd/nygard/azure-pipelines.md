# Use Azure Pipelines for CI/CD

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which tool should build, test and deploy our code?

Automated build, test and deployment makes releases repeatable and reduces manual errors. One CI/CD tool lets teams share templates, security controls and expertise.

**Options considered:**

- GitHub Actions
- GitLab CI/CD
- Azure Pipelines (chosen)
- Jenkins
- CircleCI

## Decision

We will use Azure Pipelines for CI/CD.

_Add the reasons this answer fits your organization._

## Consequences

- We get mature release pipelines with approvals and Azure integration.
- YAML and classic pipelines differ, which can confuse teams.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/ci-cd).
