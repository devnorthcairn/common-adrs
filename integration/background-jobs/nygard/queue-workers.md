# Run background work as queue-driven worker services

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we run scheduled and background jobs?

Background and scheduled work is easy to overlook until it fails silently. A shared approach makes jobs observable, retryable and owned.

**Options considered:**

- Serverless functions on a schedule
- Queue-driven worker services (chosen)
- A workflow or orchestration engine
- Cron or scheduled tasks on servers

## Decision

We will run background work as queue-driven worker services.

_Add the reasons this answer fits your organization._

## Consequences

- Work is retried, scaled and isolated from user requests.
- We run and monitor the workers and queues.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/background-jobs).
