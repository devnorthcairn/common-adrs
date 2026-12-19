---
status: accepted
date: YYYY-MM-DD
---

# Classify incidents into four severity levels with defined response times

## Context and Problem Statement

How should we classify the severity of incidents?

Severity levels decide how fast people respond, who is woken up and what gets reported. Agreeing them in advance avoids debate during an incident.

## Considered Options

* Four levels with defined response times
* Three levels, such as high, medium and low
* Based on customer impact only
* Judged case by case

## Decision Outcome

Chosen option: "Four levels with defined response times", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because everyone knows how urgently to respond and who to involve
* Bad, because levels need clear examples, or people argue about them mid-incident

## Pros and Cons of the Options

### Four levels with defined response times

* Good, because everyone knows how urgently to respond and who to involve
* Bad, because levels need clear examples, or people argue about them mid-incident

### Three levels, such as high, medium and low

* Good, because it is simple to apply under pressure
* Bad, because very different incidents can land in the same level

### Based on customer impact only

* Good, because severity reflects what customers experience
* Bad, because internal and security incidents need their own rules

### Judged case by case

* Good, because there is no process to maintain
* Bad, because response depends on who notices, and reporting is inconsistent

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/incident-severity).
