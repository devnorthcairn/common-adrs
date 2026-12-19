---
status: accepted
date: YYYY-MM-DD
---

# Generate release notes from commits or pull requests

## Context and Problem Statement

How should we tell people what changed in a release?

Release notes tell users and support teams what changed and why it matters. The audience decides whether they can be generated or need writing.

## Considered Options

* Generated from commits or pull requests
* Written for users each release
* Announced in the product
* A changelog file in the repository

## Decision Outcome

Chosen option: "Generated from commits or pull requests", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because notes are produced automatically for every release
* Bad, because they read as developer detail unless commits are written for users

## Pros and Cons of the Options

### Generated from commits or pull requests

* Good, because notes are produced automatically for every release
* Bad, because they read as developer detail unless commits are written for users

### Written for users each release

* Good, because users get clear, relevant explanations
* Bad, because someone must write them every time

### Announced in the product

* Good, because users see changes where they work
* Bad, because only notable changes are covered, so a full record is kept elsewhere

### A changelog file in the repository

* Good, because developers and integrators find changes alongside the code
* Bad, because end users rarely see it

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/release-notes).
