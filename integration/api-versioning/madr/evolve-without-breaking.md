---
status: accepted
date: YYYY-MM-DD
---

# Evolve APIs without breaking changes

## Context and Problem Statement

How should we version APIs that others depend on?

Consumers rely on APIs behaving the same over time. A versioning rule tells teams how to make changes safely and tells consumers what to expect.

## Considered Options

* Version in the URL
* Version in a header
* Evolve without breaking changes
* Date-based versions

## Decision Outcome

Chosen option: "Evolve without breaking changes", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because clients rarely need to migrate
* Bad, because old fields and behavior must be kept, sometimes for a long time

## Pros and Cons of the Options

### Version in the URL

* Good, because the version is obvious and easy to route
* Bad, because each breaking change creates a parallel set of endpoints to maintain

### Version in a header

* Good, because URLs stay stable while versions change
* Bad, because versions are less visible and harder to test in a browser

### Evolve without breaking changes

* Good, because clients rarely need to migrate
* Bad, because old fields and behavior must be kept, sometimes for a long time

### Date-based versions

* Good, because clients pin to a date and upgrade when ready
* Bad, because many dated versions can be active at once

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/api-versioning).
