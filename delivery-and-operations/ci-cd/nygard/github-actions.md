# Use GitHub Actions for CI/CD

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which tool should build, test and deploy our code?

Automated build, test and deployment makes releases repeatable and reduces manual errors. One CI/CD tool lets teams share templates, security controls and expertise.

**Options considered:**

- GitHub Actions (chosen)
- GitLab CI/CD
- Azure Pipelines
- Jenkins
- CircleCI

## Decision

We will use GitHub Actions for CI/CD.

_Add the reasons this answer fits your organization._

## Consequences

- Pipelines live next to the code, with a large library of reusable actions.
- Third-party actions need reviewing and pinning to keep the supply chain safe.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/ci-cd).
