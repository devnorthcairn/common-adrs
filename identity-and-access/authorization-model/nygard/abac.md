# Control application permissions with attribute-based policies

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should applications decide what each user is allowed to do?

Authorization decides who can see and change what, and errors here are a common cause of data breaches. A shared model makes permissions consistent and auditable across applications.

**Options considered:**

- Roles
- Attributes and policies (chosen)
- Relationships between users and resources
- Identity provider groups

## Decision

We will control application permissions with attribute-based policies.

_Add the reasons this answer fits your organization._

## Consequences

- Rules can use any context, such as department, location or data sensitivity.
- Policies are harder to test and explain.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/authorization-model).
