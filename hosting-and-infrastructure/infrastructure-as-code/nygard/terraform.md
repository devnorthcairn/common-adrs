# Define infrastructure as code with Terraform

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we define and change infrastructure?

Infrastructure created by hand drifts, is hard to review and is slow to recreate. Defining it as code makes changes reviewable, repeatable and auditable.

**Options considered:**

- Terraform (chosen)
- OpenTofu
- Bicep
- AWS CloudFormation or CDK
- Pulumi

## Decision

We will define infrastructure as code with Terraform.

_Add the reasons this answer fits your organization._

## Consequences

- We use one language across providers, with a large module ecosystem.
- We must manage Terraform state securely and keep provider versions current.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/infrastructure-as-code).
