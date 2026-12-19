---
status: accepted
date: YYYY-MM-DD
---

# Control application permissions through user-resource relationships

## Context and Problem Statement

How should applications decide what each user is allowed to do?

Authorization decides who can see and change what, and errors here are a common cause of data breaches. A shared model makes permissions consistent and auditable across applications.

## Considered Options

* Roles
* Attributes and policies
* Relationships between users and resources
* Identity provider groups

## Decision Outcome

Chosen option: "Relationships between users and resources", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because sharing and ownership models, like folders and teams, are expressed naturally
* Bad, because it usually needs a dedicated authorization service

## Pros and Cons of the Options

### Roles

* Good, because permissions are simple to understand, assign and audit
* Bad, because fine-grained or per-record rules lead to many roles

### Attributes and policies

* Good, because rules can use any context, such as department, location or data sensitivity
* Bad, because policies are harder to test and explain

### Relationships between users and resources

* Good, because sharing and ownership models, like folders and teams, are expressed naturally
* Bad, because it usually needs a dedicated authorization service

### Identity provider groups

* Good, because access is managed centrally alongside joiners and leavers
* Bad, because applications depend on group naming and membership being kept tidy

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/authorization-model).
