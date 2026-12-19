---
status: accepted
date: YYYY-MM-DD
---

# Change database schemas with numbered SQL scripts applied by a person

## Context and Problem Statement

How should we change database schemas?

Uncontrolled schema changes cause outages and environments that don't match. A shared, versioned approach makes database changes reviewable and repeatable.

## Considered Options

* Our framework's migrations
* Flyway or Liquibase
* State-based schema projects
* Numbered SQL scripts applied by hand

## Decision Outcome

Chosen option: "Numbered SQL scripts applied by hand", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because every change is reviewed and applied deliberately
* Bad, because it relies on people applying scripts in order, so environments can drift

## Pros and Cons of the Options

### Our framework's migrations

* Good, because migrations live with the application code and run in pipelines
* Bad, because each framework has its own tool, so practices differ between teams

### Flyway or Liquibase

* Good, because we get one versioned migration process across languages and databases
* Bad, because it is another tool for teams to learn

### State-based schema projects

* Good, because tools work out the changes from the target schema
* Bad, because generated changes need careful review to avoid data loss

### Numbered SQL scripts applied by hand

* Good, because every change is reviewed and applied deliberately
* Bad, because it relies on people applying scripts in order, so environments can drift

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/schema-migrations).
