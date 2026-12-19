# Keep secrets in HashiCorp Vault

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
- HashiCorp Vault (chosen)
- CI/CD platform secrets

## Decision

We will keep secrets in HashiCorp Vault.

_Add the reasons this answer fits your organization._

## Consequences

- We get one secrets platform across clouds, with dynamic short-lived credentials.
- We must run Vault securely or pay for the managed service.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/secrets-management).
