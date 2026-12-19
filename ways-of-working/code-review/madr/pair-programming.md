---
status: accepted
date: YYYY-MM-DD
---

# Review code through pair or ensemble programming

## Context and Problem Statement

How should code changes be reviewed before they merge?

Code review catches defects, spreads knowledge and keeps standards consistent. A shared rule makes expectations clear and can be enforced by branch protection.

## Considered Options

* One approving reviewer
* Two approving reviewers
* Pair or ensemble programming
* Review depends on risk

## Decision Outcome

Chosen option: "Pair or ensemble programming", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because review happens as code is written, and knowledge spreads quickly
* Bad, because it takes more people's time per change and doesn't suit every task

## Pros and Cons of the Options

### One approving reviewer

* Good, because every change gets a second pair of eyes without slowing delivery much
* Bad, because reviews can become a formality without clear expectations

### Two approving reviewers

* Good, because risky changes get more scrutiny
* Bad, because changes wait longer, and reviewers become a bottleneck

### Pair or ensemble programming

* Good, because review happens as code is written, and knowledge spreads quickly
* Bad, because it takes more people's time per change and doesn't suit every task

### Review depends on risk

* Good, because low-risk changes move quickly and high-risk changes get scrutiny
* Bad, because we need clear, shared rules for what counts as risky

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/code-review).
