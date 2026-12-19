# Use CircleCI for CI/CD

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
- Jenkins
- CircleCI (chosen)

## Decision

We will use CircleCI for CI/CD.

_Add the reasons this answer fits your organization._

## Consequences

- We get fast, hosted pipelines that work with several source control platforms.
- It is another vendor and bill alongside source control.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/ci-cd).
