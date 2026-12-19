# Buy TLS certificates and install them by hand

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we issue and renew TLS certificates?

Expired certificates are a common, avoidable cause of outages. A shared approach decides who is responsible for renewal and how it is automated.

**Options considered:**

- Our hosting platform manages them
- Automated ACME issuance
- Bought from a certificate authority and installed by hand (chosen)
- Kept in a key vault with automatic renewal

## Decision

We will buy TLS certificates and install them by hand.

_Add the reasons this answer fits your organization._

## Consequences

- We get the validation levels some customers or partners expect.
- Expiry is tracked by people, and missed renewals cause outages.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/certificate-management).
