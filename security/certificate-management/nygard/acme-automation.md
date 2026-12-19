# Issue and renew TLS certificates automatically with ACME

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we issue and renew TLS certificates?

Expired certificates are a common, avoidable cause of outages. A shared approach decides who is responsible for renewal and how it is automated.

**Options considered:**

- Our hosting platform manages them
- Automated ACME issuance (chosen)
- Bought from a certificate authority and installed by hand
- Kept in a key vault with automatic renewal

## Decision

We will issue and renew TLS certificates automatically with ACME.

_Add the reasons this answer fits your organization._

## Consequences

- Free, short-lived certificates renew without anyone remembering.
- Each place certificates are used needs automation set up.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/certificate-management).
