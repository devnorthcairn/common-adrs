# Use GitLab CI/CD

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which tool should build, test and deploy our code?

Automated build, test and deployment makes releases repeatable and reduces manual errors. One CI/CD tool lets teams share templates, security controls and expertise.

**Options considered:**

- GitHub Actions
- GitLab CI/CD (chosen)
- Azure Pipelines
- Jenkins
- CircleCI

## Decision

We will use GitLab CI/CD.

_Add the reasons this answer fits your organization._

## Consequences

- Pipelines, environments and security scans are built into GitLab.
- It works best when code is also hosted in GitLab.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/ci-cd).
