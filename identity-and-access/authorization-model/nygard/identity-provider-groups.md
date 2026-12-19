# Control application permissions with identity provider groups

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should applications decide what each user is allowed to do?

Authorization decides who can see and change what, and errors here are a common cause of data breaches. A shared model makes permissions consistent and auditable across applications.

**Options considered:**

- Roles
- Attributes and policies
- Relationships between users and resources
- Identity provider groups (chosen)

## Decision

We will control application permissions with identity provider groups.

_Add the reasons this answer fits your organization._

## Consequences

- Access is managed centrally alongside joiners and leavers.
- Applications depend on group naming and membership being kept tidy.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/authorization-model).
