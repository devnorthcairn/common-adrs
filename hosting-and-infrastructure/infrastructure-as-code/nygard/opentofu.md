# Define infrastructure as code with OpenTofu

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we define and change infrastructure?

Infrastructure created by hand drifts, is hard to review and is slow to recreate. Defining it as code makes changes reviewable, repeatable and auditable.

**Options considered:**

- Terraform
- OpenTofu (chosen)
- Bicep
- AWS CloudFormation or CDK
- Pulumi

## Decision

We will define infrastructure as code with OpenTofu.

_Add the reasons this answer fits your organization._

## Consequences

- We get Terraform-compatible tooling under an open-source license.
- Some newer Terraform features and commercial integrations may lag or differ.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/infrastructure-as-code).
