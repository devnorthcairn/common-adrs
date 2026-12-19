---
status: accepted
date: YYYY-MM-DD
---

# Keep prompts in code, versioned and released with the application

## Context and Problem Statement

Where should we keep the prompts our applications use?

Prompts shape how AI features behave, so changing one is like changing code. Where they live decides how changes are reviewed, tested and rolled back.

## Considered Options

* In code, versioned with the app
* In a prompt management tool
* In configuration

## Decision Outcome

Chosen option: "In code, versioned with the app", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because prompt changes are reviewed and tested like any code
* Bad, because changing a prompt needs a release

## Pros and Cons of the Options

### In code, versioned with the app

* Good, because prompt changes are reviewed and tested like any code
* Bad, because changing a prompt needs a release

### In a prompt management tool

* Good, because prompts can be tested, compared and changed without a release
* Bad, because it adds a tool, and changes can bypass normal review

### In configuration

* Good, because prompts can change without a release using existing tooling
* Bad, because configuration changes need their own review and rollback

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/prompt-management).
