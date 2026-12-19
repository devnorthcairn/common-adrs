---
status: accepted
date: YYYY-MM-DD
---

# Keep technical documentation in the code repository

## Context and Problem Statement

Where should technical documentation live?

Documentation is only useful if people can find it and trust that it is current. A single home stops the same topic being documented in several places.

## Considered Options

* In the code repository
* Confluence
* SharePoint or Loop
* Notion
* A developer portal

## Decision Outcome

Chosen option: "In the code repository", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because docs are reviewed and versioned with the code they describe
* Bad, because non-developers find it harder to read and contribute

## Pros and Cons of the Options

### In the code repository

* Good, because docs are reviewed and versioned with the code they describe
* Bad, because non-developers find it harder to read and contribute

### Confluence

* Good, because anyone can find and edit pages with rich formatting
* Bad, because pages drift from the code because they aren't reviewed with it

### SharePoint or Loop

* Good, because docs sit in Microsoft 365 alongside other company content
* Bad, because code samples, diagrams and versioning are clumsy

### Notion

* Good, because pages are flexible and pleasant to write
* Bad, because access control and structure need discipline as it grows

### A developer portal

* Good, because docs, service ownership and APIs are found in one catalogue
* Bad, because running a portal takes ongoing platform effort

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/documentation-home).
