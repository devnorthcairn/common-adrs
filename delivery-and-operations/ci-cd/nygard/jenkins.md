# Use Jenkins for CI/CD

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which tool should build, test and deploy our code?

Automated build, test and deployment makes releases repeatable and reduces manual errors. One CI/CD tool lets teams share templates, security controls and expertise.

**Options considered:**

- GitHub Actions
- GitLab CI/CD
- Azure Pipelines
- Jenkins (chosen)
- CircleCI

## Decision

We will use Jenkins for CI/CD.

_Add the reasons this answer fits your organization._

## Consequences

- We get almost unlimited flexibility from a self-hosted tool.
- We own its servers, plugins, upgrades and security.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/ci-cd).
