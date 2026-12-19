---
status: accepted
date: YYYY-MM-DD
---

# Store files in the database alongside other data

## Context and Problem Statement

Where should applications store uploaded files and documents?

Where files are stored affects cost, performance, backup and who can reach them. Moving large amounts of stored files later is slow, so the choice tends to stick.

## Considered Options

* Cloud object storage
* In the database
* Network file shares
* A document management system

## Decision Outcome

Chosen option: "In the database", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because files are backed up and secured with the rest of the data
* Bad, because the database grows quickly and becomes slower and costlier

## Pros and Cons of the Options

### Cloud object storage

* Good, because storage is cheap, durable and scales without limit
* Bad, because access control and links to files need careful design

### In the database

* Good, because files are backed up and secured with the rest of the data
* Bad, because the database grows quickly and becomes slower and costlier

### Network file shares

* Good, because existing tools and people can open files directly
* Bad, because shares are harder to scale and secure for applications

### A document management system

* Good, because versioning, retention and permissions come built in
* Bad, because applications depend on its APIs and licensing

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/file-storage).
