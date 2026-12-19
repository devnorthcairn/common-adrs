---
status: accepted
date: YYYY-MM-DD
---

# Keep a scaled-down standby of critical systems in a second region

## Context and Problem Statement

How should we recover if we lose a whole region or data center?

Losing a region or data center is rare but long and disruptive. The approach decides recovery time, ongoing cost and how much complexity the team takes on.

## Considered Options

* Run in two regions at once
* Warm standby in a second region
* Restore from backups in another region
* Wait for the region and rebuild there

## Decision Outcome

Chosen option: "Warm standby in a second region", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because recovery takes minutes to hours by scaling up the standby
* Bad, because the standby costs money and must be kept in step with production

## Pros and Cons of the Options

### Run in two regions at once

* Good, because losing a region causes little or no outage
* Bad, because it roughly doubles running costs, and data must stay consistent across regions

### Warm standby in a second region

* Good, because recovery takes minutes to hours by scaling up the standby
* Bad, because the standby costs money and must be kept in step with production

### Restore from backups in another region

* Good, because ongoing cost is low
* Bad, because recovery takes hours or days and needs a rehearsed, automated rebuild

### Wait for the region and rebuild there

* Good, because there is no cost for a second region
* Bad, because an outage lasts as long as the provider's

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/disaster-recovery).
