# Control application permissions through user-resource relationships

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should applications decide what each user is allowed to do?

Authorization decides who can see and change what, and errors here are a common cause of data breaches. A shared model makes permissions consistent and auditable across applications.

**Options considered:**

- Roles
- Attributes and policies
- Relationships between users and resources (chosen)
- Identity provider groups

## Decision

We will control application permissions through user-resource relationships.

_Add the reasons this answer fits your organization._

## Consequences

- Sharing and ownership models, like folders and teams, are expressed naturally.
- It usually needs a dedicated authorization service.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/authorization-model).
