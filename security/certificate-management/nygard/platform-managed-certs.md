# Let our hosting platform issue and renew TLS certificates

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we issue and renew TLS certificates?

Expired certificates are a common, avoidable cause of outages. A shared approach decides who is responsible for renewal and how it is automated.

**Options considered:**

- Our hosting platform manages them (chosen)
- Automated ACME issuance
- Bought from a certificate authority and installed by hand
- Kept in a key vault with automatic renewal

## Decision

We will let our hosting platform issue and renew TLS certificates.

_Add the reasons this answer fits your organization._

## Consequences

- Certificates renew automatically with nothing to track.
- Custom or wildcard needs may not be supported everywhere.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/certificate-management).
