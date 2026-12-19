# Keep secrets in Google Secret Manager

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Where should we keep secrets such as passwords, keys and connection strings?

Secrets in code, configuration files or chat are a common cause of breaches. A single, audited store makes access, rotation and leaver processes manageable.

**Options considered:**

- Azure Key Vault
- AWS Secrets Manager
- Google Secret Manager (chosen)
- HashiCorp Vault
- CI/CD platform secrets

## Decision

We will keep secrets in Google Secret Manager.

_Add the reasons this answer fits your organization._

## Consequences

- Secrets are encrypted, versioned and controlled by Google Cloud IAM.
- Workloads outside Google Cloud need extra set-up to read them.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/secrets-management).
