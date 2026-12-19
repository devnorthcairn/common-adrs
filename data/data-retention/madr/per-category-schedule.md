---
status: accepted
date: YYYY-MM-DD
---

# Keep data according to a retention schedule for each category

## Context and Problem Statement

How long should we keep personal and operational data?

Keeping data longer than needed adds cost and privacy risk, while deleting it too soon can break legal or business requirements. A clear retention rule gives systems something concrete to implement.

## Considered Options

* A retention schedule per data category
* One fixed period for everything
* Keep until someone asks for deletion

## Decision Outcome

Chosen option: "A retention schedule per data category", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because retention matches legal and business needs for each kind of data
* Bad, because systems must support deleting or archiving data automatically

## Pros and Cons of the Options

### A retention schedule per data category

* Good, because retention matches legal and business needs for each kind of data
* Bad, because systems must support deleting or archiving data automatically

### One fixed period for everything

* Good, because it is simple to explain and implement
* Bad, because some data is kept longer than necessary, and some not long enough

### Keep until someone asks for deletion

* Good, because nothing is lost by accident
* Bad, because storage grows, and holding personal data indefinitely can breach data protection law

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/data-retention).
