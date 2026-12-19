# Authenticate services with managed or workload identities

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should services authenticate to databases and other services?

Services need to prove who they are to each other without people handling credentials. The approach decides how many secrets exist, who can see them and how leaks are contained.

**Options considered:**

- Managed or workload identities (chosen)
- Short-lived tokens from a secrets platform
- Keys and passwords kept in a secrets store
- Mutual TLS certificates

## Decision

We will authenticate services with managed or workload identities.

_Add the reasons this answer fits your organization._

## Consequences

- There are no secrets to store or rotate.
- Every target service must support identity-based access.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/workload-identity).
