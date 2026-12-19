---
status: accepted
date: YYYY-MM-DD
---

# Run scheduled jobs with cron on servers

## Context and Problem Statement

How should we run scheduled and background jobs?

Background and scheduled work is easy to overlook until it fails silently. A shared approach makes jobs observable, retryable and owned.

## Considered Options

* Serverless functions on a schedule
* Queue-driven worker services
* A workflow or orchestration engine
* Cron or scheduled tasks on servers

## Decision Outcome

Chosen option: "Cron or scheduled tasks on servers", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because it is simple and familiar
* Bad, because jobs fail silently unless monitored, and the server is a single point of failure

## Pros and Cons of the Options

### Serverless functions on a schedule

* Good, because there's nothing to keep running, and we pay per run
* Bad, because long-running jobs hit execution time limits

### Queue-driven worker services

* Good, because work is retried, scaled and isolated from user requests
* Bad, because we run and monitor the workers and queues

### A workflow or orchestration engine

* Good, because multi-step jobs keep their state and resume after failures
* Bad, because it is another platform to learn and operate

### Cron or scheduled tasks on servers

* Good, because it is simple and familiar
* Bad, because jobs fail silently unless monitored, and the server is a single point of failure

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/background-jobs).
