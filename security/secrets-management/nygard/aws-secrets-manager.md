# Keep secrets in AWS Secrets Manager

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Where should we keep secrets such as passwords, keys and connection strings?

Secrets in code, configuration files or chat are a common cause of breaches. A single, audited store makes access, rotation and leaver processes manageable.

**Options considered:**

- Azure Key Vault
- AWS Secrets Manager (chosen)
- Google Secret Manager
- HashiCorp Vault
- CI/CD platform secrets

## Decision

We will keep secrets in AWS Secrets Manager.

_Add the reasons this answer fits your organization._

## Consequences

- Secrets are encrypted, access-controlled and can rotate automatically.
- Costs are per secret, and access outside AWS needs extra set-up.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/secrets-management).
