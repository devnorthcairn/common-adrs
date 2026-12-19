---
status: accepted
date: YYYY-MM-DD
---

# Buy TLS certificates and install them by hand

## Context and Problem Statement

How should we issue and renew TLS certificates?

Expired certificates are a common, avoidable cause of outages. A shared approach decides who is responsible for renewal and how it is automated.

## Considered Options

* Our hosting platform manages them
* Automated ACME issuance
* Bought from a certificate authority and installed by hand
* Kept in a key vault with automatic renewal

## Decision Outcome

Chosen option: "Bought from a certificate authority and installed by hand", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because we get the validation levels some customers or partners expect
* Bad, because expiry is tracked by people, and missed renewals cause outages

## Pros and Cons of the Options

### Our hosting platform manages them

* Good, because certificates renew automatically with nothing to track
* Bad, because custom or wildcard needs may not be supported everywhere

### Automated ACME issuance

* Good, because free, short-lived certificates renew without anyone remembering
* Bad, because each place certificates are used needs automation set up

### Bought from a certificate authority and installed by hand

* Good, because we get the validation levels some customers or partners expect
* Bad, because expiry is tracked by people, and missed renewals cause outages

### Kept in a key vault with automatic renewal

* Good, because certificates are stored, renewed and audited in one place
* Bad, because every service must be able to read certificates from the vault

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/certificate-management).
