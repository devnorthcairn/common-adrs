# Authenticate services to each other with mutual TLS

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should services authenticate to databases and other services?

Services need to prove who they are to each other without people handling credentials. The approach decides how many secrets exist, who can see them and how leaks are contained.

**Options considered:**

- Managed or workload identities
- Short-lived tokens from a secrets platform
- Keys and passwords kept in a secrets store
- Mutual TLS certificates (chosen)

## Decision

We will authenticate services to each other with mutual TLS.

_Add the reasons this answer fits your organization._

## Consequences

- Every connection is authenticated and encrypted.
- Issuing and rotating certificates needs automation.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/workload-identity).
