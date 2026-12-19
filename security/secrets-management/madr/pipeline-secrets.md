---
status: accepted
date: YYYY-MM-DD
---

# Keep secrets in our CI/CD platform's secret store

## Context and Problem Statement

Where should we keep secrets such as passwords, keys and connection strings?

Secrets in code, configuration files or chat are a common cause of breaches. A single, audited store makes access, rotation and leaver processes manageable.

## Considered Options

* Azure Key Vault
* AWS Secrets Manager
* Google Secret Manager
* HashiCorp Vault
* CI/CD platform secrets

## Decision Outcome

Chosen option: "CI/CD platform secrets", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because secrets are simple to use in pipelines with nothing extra to run
* Bad, because rotation, auditing and access by running applications are limited

## Pros and Cons of the Options

### Azure Key Vault

* Good, because secrets are encrypted, access-controlled and audited, with managed identity access from Azure
* Bad, because workloads outside Azure need extra set-up to read them

### AWS Secrets Manager

* Good, because secrets are encrypted, access-controlled and can rotate automatically
* Bad, because costs are per secret, and access outside AWS needs extra set-up

### Google Secret Manager

* Good, because secrets are encrypted, versioned and controlled by Google Cloud IAM
* Bad, because workloads outside Google Cloud need extra set-up to read them

### HashiCorp Vault

* Good, because we get one secrets platform across clouds, with dynamic short-lived credentials
* Bad, because we must run Vault securely or pay for the managed service

### CI/CD platform secrets

* Good, because secrets are simple to use in pipelines with nothing extra to run
* Bad, because rotation, auditing and access by running applications are limited

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/secrets-management).
