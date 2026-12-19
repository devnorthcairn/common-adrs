---
status: accepted
date: YYYY-MM-DD
---

# Authenticate services with short-lived credentials issued on demand

## Context and Problem Statement

How should services authenticate to databases and other services?

Services need to prove who they are to each other without people handling credentials. The approach decides how many secrets exist, who can see them and how leaks are contained.

## Considered Options

* Managed or workload identities
* Short-lived tokens from a secrets platform
* Keys and passwords kept in a secrets store
* Mutual TLS certificates

## Decision Outcome

Chosen option: "Short-lived tokens from a secrets platform", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because credentials expire quickly, limiting the damage if they leak
* Bad, because it depends on the secrets platform being available

## Pros and Cons of the Options

### Managed or workload identities

* Good, because there are no secrets to store or rotate
* Bad, because every target service must support identity-based access

### Short-lived tokens from a secrets platform

* Good, because credentials expire quickly, limiting the damage if they leak
* Bad, because it depends on the secrets platform being available

### Keys and passwords kept in a secrets store

* Good, because it works with almost any service
* Bad, because secrets need rotating and can still leak through logs or configuration

### Mutual TLS certificates

* Good, because every connection is authenticated and encrypted
* Bad, because issuing and rotating certificates needs automation

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/workload-identity).
