---
status: accepted
date: YYYY-MM-DD
---

# Identify records with auto-incrementing integers

## Context and Problem Statement

What kind of identifiers should our records use?

Identifier format affects database performance, how data can be merged or synchronized, and what identifiers reveal in URLs. Changing it later means migrating every reference.

## Considered Options

* Auto-incrementing integers
* Random UUIDs
* Time-ordered UUIDs or ULIDs
* Natural keys from the data

## Decision Outcome

Chosen option: "Auto-incrementing integers", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because identifiers are small, fast to index and easy to read
* Bad, because they reveal how many records exist and clash when data is merged

## Pros and Cons of the Options

### Auto-incrementing integers

* Good, because identifiers are small, fast to index and easy to read
* Bad, because they reveal how many records exist and clash when data is merged

### Random UUIDs

* Good, because identifiers can be created anywhere without clashing
* Bad, because random values index less efficiently and are hard to read

### Time-ordered UUIDs or ULIDs

* Good, because identifiers are unique anywhere and index efficiently
* Bad, because they reveal roughly when a record was created

### Natural keys from the data

* Good, because identifiers mean something to people
* Bad, because real-world values change, and changing a key ripples through related data

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/record-identifiers).
