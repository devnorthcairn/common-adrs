---
status: accepted
date: YYYY-MM-DD
---

# Test security continuously with a bug bounty or testing service

## Context and Problem Statement

How often should our systems be penetration tested?

Penetration tests find weaknesses that automated tools miss, and customers often ask for evidence of them. Agreeing the frequency sets the budget and the assurance offered.

## Considered Options

* Annually and after major changes
* Continuously, with a bug bounty or testing service
* Before launching new systems only
* Automated scanning only

## Decision Outcome

Chosen option: "Continuously, with a bug bounty or testing service", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because issues are found throughout the year
* Bad, because it needs a process to triage a steady flow of reports

## Pros and Cons of the Options

### Annually and after major changes

* Good, because customers and auditors get the evidence they usually ask for
* Bad, because weaknesses introduced between tests can go unnoticed

### Continuously, with a bug bounty or testing service

* Good, because issues are found throughout the year
* Bad, because it needs a process to triage a steady flow of reports

### Before launching new systems only

* Good, because major new risks are caught before exposure
* Bad, because existing systems aren't retested as they change

### Automated scanning only

* Good, because it is cheap and frequent
* Bad, because logic flaws and chained attacks are missed

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/penetration-testing).
