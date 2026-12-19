---
status: accepted
date: YYYY-MM-DD
---

# Allow production changes only through automated pipelines

## Context and Problem Statement

How should people get administrator access to production?

Administrator access to production is the most valuable target for attackers and the easiest way to cause outages by mistake. A clear rule balances safety with the ability to respond to incidents.

## Considered Options

* Just-in-time elevation with approval
* Separate admin accounts
* Changes only through pipelines
* Standing access for named engineers

## Decision Outcome

Chosen option: "Changes only through pipelines", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because every change is reviewed, repeatable and recorded
* Bad, because investigating live incidents needs a separate, controlled route

## Pros and Cons of the Options

### Just-in-time elevation with approval

* Good, because nobody holds standing admin rights, and every elevation is logged
* Bad, because urgent fixes wait on approval unless break-glass access is planned

### Separate admin accounts

* Good, because everyday accounts can't change production, limiting damage from phishing
* Bad, because admin accounts still hold standing rights

### Changes only through pipelines

* Good, because every change is reviewed, repeatable and recorded
* Bad, because investigating live incidents needs a separate, controlled route

### Standing access for named engineers

* Good, because incidents can be handled immediately
* Bad, because a compromised account has full access, and audits are harder

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/privileged-access).
