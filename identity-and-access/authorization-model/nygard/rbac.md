# Control application permissions with roles

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should applications decide what each user is allowed to do?

Authorization decides who can see and change what, and errors here are a common cause of data breaches. A shared model makes permissions consistent and auditable across applications.

**Options considered:**

- Roles (chosen)
- Attributes and policies
- Relationships between users and resources
- Identity provider groups

## Decision

We will control application permissions with roles.

_Add the reasons this answer fits your organization._

## Consequences

- Permissions are simple to understand, assign and audit.
- Fine-grained or per-record rules lead to many roles.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/authorization-model).
