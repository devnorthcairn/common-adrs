---
status: accepted
date: YYYY-MM-DD
---

# Define infrastructure as code with AWS CloudFormation or CDK

## Context and Problem Statement

How should we define and change infrastructure?

Infrastructure created by hand drifts, is hard to review and is slow to recreate. Defining it as code makes changes reviewable, repeatable and auditable.

## Considered Options

* Terraform
* OpenTofu
* Bicep
* AWS CloudFormation or CDK
* Pulumi

## Decision Outcome

Chosen option: "AWS CloudFormation or CDK", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because we get native AWS support, and CDK lets us use general-purpose languages
* Bad, because these tools only cover AWS, so other platforms need different tooling

## Pros and Cons of the Options

### Terraform

* Good, because we use one language across providers, with a large module ecosystem
* Bad, because we must manage Terraform state securely and keep provider versions current

### OpenTofu

* Good, because we get Terraform-compatible tooling under an open-source license
* Bad, because some newer Terraform features and commercial integrations may lag or differ

### Bicep

* Good, because we get first-class Azure support with no state file to manage
* Bad, because Bicep only covers Azure, so other platforms need different tooling

### AWS CloudFormation or CDK

* Good, because we get native AWS support, and CDK lets us use general-purpose languages
* Bad, because these tools only cover AWS, so other platforms need different tooling

### Pulumi

* Good, because we write infrastructure in general-purpose languages across providers
* Bad, because we depend on Pulumi's state management service or run our own backend

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/infrastructure-as-code).
