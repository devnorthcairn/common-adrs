---
status: accepted
date: YYYY-MM-DD
---

# Rotate secrets and keys automatically every few days or weeks

## Context and Problem Statement

How often should we rotate secrets and keys?

Secrets such as passwords, API keys and connection strings leak through logs, code and people leaving. Rotating them limits how long a leak is useful, but only if applications handle the change.

## Considered Options

* Automatically, every few days or weeks
* On a fixed schedule, such as every 90 days
* Avoid secrets with managed identities
* Only when a secret may be exposed

## Decision Outcome

Chosen option: "Automatically, every few days or weeks", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because a leaked secret stops working quickly
* Bad, because every application must pick up new secrets without a restart or release

## Pros and Cons of the Options

### Automatically, every few days or weeks

* Good, because a leaked secret stops working quickly
* Bad, because every application must pick up new secrets without a restart or release

### On a fixed schedule, such as every 90 days

* Good, because rotation is predictable and easy to audit
* Bad, because manual rotation is error-prone and can cause outages

### Avoid secrets with managed identities

* Good, because there is little left to rotate or leak
* Bad, because not every service or tool supports managed identities

### Only when a secret may be exposed

* Good, because there is no routine rotation work
* Bad, because leaks that go unnoticed leave secrets usable indefinitely

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/secret-rotation).
