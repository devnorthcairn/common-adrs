# Define infrastructure as code with Pulumi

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
- AWS CloudFormation or CDK
- Pulumi (chosen)

## Decision

We will define infrastructure as code with Pulumi.

_Add the reasons this answer fits your organization._

## Consequences

- We write infrastructure in general-purpose languages across providers.
- We depend on Pulumi's state management service or run our own backend.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/infrastructure-as-code).
