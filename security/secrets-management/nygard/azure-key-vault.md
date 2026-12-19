# Keep secrets in Azure Key Vault

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Where should we keep secrets such as passwords, keys and connection strings?

Secrets in code, configuration files or chat are a common cause of breaches. A single, audited store makes access, rotation and leaver processes manageable.

**Options considered:**

- Azure Key Vault (chosen)
- AWS Secrets Manager
- Google Secret Manager
- HashiCorp Vault
- CI/CD platform secrets

## Decision

We will keep secrets in Azure Key Vault.

_Add the reasons this answer fits your organization._

## Consequences

- Secrets are encrypted, access-controlled and audited, with managed identity access from Azure.
- Workloads outside Azure need extra set-up to read them.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/secrets-management).
