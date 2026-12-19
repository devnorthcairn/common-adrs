# Authenticate services with short-lived credentials issued on demand

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should services authenticate to databases and other services?

Services need to prove who they are to each other without people handling credentials. The approach decides how many secrets exist, who can see them and how leaks are contained.

**Options considered:**

- Managed or workload identities
- Short-lived tokens from a secrets platform (chosen)
- Keys and passwords kept in a secrets store
- Mutual TLS certificates

## Decision

We will authenticate services with short-lived credentials issued on demand.

_Add the reasons this answer fits your organization._

## Consequences

- Credentials expire quickly, limiting the damage if they leak.
- It depends on the secrets platform being available.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/workload-identity).
