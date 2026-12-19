---
status: accepted
date: YYYY-MM-DD
---

# Manage on-call and incidents with a dedicated on-call service

## Context and Problem Statement

How should people be alerted and incidents coordinated?

When systems fail, the right person needs to know quickly and know what to do. A shared incident process shortens outages and makes follow-up reviews consistent.

## Considered Options

* PagerDuty
* Another dedicated on-call service
* Our monitoring tool's alerting
* Alerts to a chat channel

## Decision Outcome

Chosen option: "Another dedicated on-call service", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because we get reliable alerting and rotas
* Bad, because check the vendor's roadmap and pricing, as this market changes often

## Pros and Cons of the Options

### PagerDuty

* Good, because we get mature on-call scheduling, escalation and incident workflows
* Bad, because licenses are per user and can be costly for wide rotas

### Another dedicated on-call service

* Good, because we get reliable alerting and rotas
* Bad, because check the vendor's roadmap and pricing, as this market changes often

### Our monitoring tool's alerting

* Good, because there's no extra tool to buy or set up
* Bad, because rotas, escalation and incident records are basic

### Alerts to a chat channel

* Good, because everyone sees alerts where they already work
* Bad, because out-of-hours alerts are easy to miss, and nobody is clearly responsible

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/incident-management).
