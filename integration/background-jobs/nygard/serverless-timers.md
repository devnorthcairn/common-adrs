# Run scheduled jobs as serverless functions

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we run scheduled and background jobs?

Background and scheduled work is easy to overlook until it fails silently. A shared approach makes jobs observable, retryable and owned.

**Options considered:**

- Serverless functions on a schedule (chosen)
- Queue-driven worker services
- A workflow or orchestration engine
- Cron or scheduled tasks on servers

## Decision

We will run scheduled jobs as serverless functions.

_Add the reasons this answer fits your organization._

## Consequences

- There's nothing to keep running, and we pay per run.
- Long-running jobs hit execution time limits.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/background-jobs).
