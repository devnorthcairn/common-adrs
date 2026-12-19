---
status: accepted
date: YYYY-MM-DD
---

# Number releases with semantic versioning

## Context and Problem Statement

How should we number releases?

Consistent version numbers make releases traceable for support, customers and dependent systems. A shared scheme avoids confusion between products.

## Considered Options

* Semantic versioning
* Calendar versioning
* Build numbers or commit ids

## Decision Outcome

Chosen option: "Semantic versioning", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because version numbers tell consumers whether a change is breaking
* Bad, because teams must judge consistently what counts as breaking

## Pros and Cons of the Options

### Semantic versioning

* Good, because version numbers tell consumers whether a change is breaking
* Bad, because teams must judge consistently what counts as breaking

### Calendar versioning

* Good, because it is obvious how recent a release is
* Bad, because the number doesn't say whether a change is breaking

### Build numbers or commit ids

* Good, because it is fully automatic and exactly traceable
* Bad, because it means little to customers or support staff

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/versioning-scheme).
