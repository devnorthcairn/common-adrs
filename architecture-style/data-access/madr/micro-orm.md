---
status: accepted
date: YYYY-MM-DD
---

# Access the database with hand-written SQL and a lightweight mapper

## Context and Problem Statement

How should application code read and write the database?

How code talks to the database affects performance, security and how easily schemas can change. A shared approach makes code familiar across teams.

## Considered Options

* A full ORM
* A lightweight mapper with hand-written SQL
* Stored procedures
* A type-safe query builder

## Decision Outcome

Chosen option: "A lightweight mapper with hand-written SQL", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because queries are explicit and fast
* Bad, because more code to write and keep in step with the schema

## Pros and Cons of the Options

### A full ORM

* Good, because common operations need little code, and models are typed
* Bad, because generated queries can be inefficient without care

### A lightweight mapper with hand-written SQL

* Good, because queries are explicit and fast
* Bad, because more code to write and keep in step with the schema

### Stored procedures

* Good, because data rules and permissions are enforced in the database
* Bad, because logic is split between application and database code

### A type-safe query builder

* Good, because queries are composable and checked at build time
* Bad, because teams learn the builder's own syntax

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/data-access).
