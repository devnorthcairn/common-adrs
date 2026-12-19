# Keep secrets in our CI/CD platform's secret store

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Where should we keep secrets such as passwords, keys and connection strings?

Secrets in code, configuration files or chat are a common cause of breaches. A single, audited store makes access, rotation and leaver processes manageable.

**Options considered:**

- Azure Key Vault
- AWS Secrets Manager
- Google Secret Manager
- HashiCorp Vault
- CI/CD platform secrets (chosen)

## Decision

We will keep secrets in our CI/CD platform's secret store.

_Add the reasons this answer fits your organization._

## Consequences

- Secrets are simple to use in pipelines with nothing extra to run.
- Rotation, auditing and access by running applications are limited.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/secrets-management).
