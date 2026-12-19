# Define infrastructure as code with AWS CloudFormation or CDK

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we define and change infrastructure?

Infrastructure created by hand drifts, is hard to review and is slow to recreate. Defining it as code makes changes reviewable, repeatable and auditable.

**Options considered:**

- Terraform
- OpenTofu
- Bicep
- AWS CloudFormation or CDK (chosen)
- Pulumi

## Decision

We will define infrastructure as code with AWS CloudFormation or CDK.

_Add the reasons this answer fits your organization._

## Consequences

- We get native AWS support, and CDK lets us use general-purpose languages.
- These tools only cover AWS, so other platforms need different tooling.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/infrastructure-as-code).
