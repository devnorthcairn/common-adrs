# Authenticate services with keys and passwords kept in a secrets store

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should services authenticate to databases and other services?

Services need to prove who they are to each other without people handling credentials. The approach decides how many secrets exist, who can see them and how leaks are contained.

**Options considered:**

- Managed or workload identities
- Short-lived tokens from a secrets platform
- Keys and passwords kept in a secrets store (chosen)
- Mutual TLS certificates

## Decision

We will authenticate services with keys and passwords kept in a secrets store.

_Add the reasons this answer fits your organization._

## Consequences

- It works with almost any service.
- Secrets need rotating and can still leak through logs or configuration.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/workload-identity).
