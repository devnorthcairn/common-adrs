# Keep TLS certificates in a key vault with automatic renewal

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we issue and renew TLS certificates?

Expired certificates are a common, avoidable cause of outages. A shared approach decides who is responsible for renewal and how it is automated.

**Options considered:**

- Our hosting platform manages them
- Automated ACME issuance
- Bought from a certificate authority and installed by hand
- Kept in a key vault with automatic renewal (chosen)

## Decision

We will keep TLS certificates in a key vault with automatic renewal.

_Add the reasons this answer fits your organization._

## Consequences

- Certificates are stored, renewed and audited in one place.
- Every service must be able to read certificates from the vault.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/certificate-management).
