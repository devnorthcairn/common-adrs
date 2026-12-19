# Run scheduled jobs with cron on servers

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we run scheduled and background jobs?

Background and scheduled work is easy to overlook until it fails silently. A shared approach makes jobs observable, retryable and owned.

**Options considered:**

- Serverless functions on a schedule
- Queue-driven worker services
- A workflow or orchestration engine
- Cron or scheduled tasks on servers (chosen)

## Decision

We will run scheduled jobs with cron on servers.

_Add the reasons this answer fits your organization._

## Consequences

- It is simple and familiar.
- Jobs fail silently unless monitored, and the server is a single point of failure.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/background-jobs).
