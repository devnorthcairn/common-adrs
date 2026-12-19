# Run long-running jobs in a workflow engine

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we run scheduled and background jobs?

Background and scheduled work is easy to overlook until it fails silently. A shared approach makes jobs observable, retryable and owned.

**Options considered:**

- Serverless functions on a schedule
- Queue-driven worker services
- A workflow or orchestration engine (chosen)
- Cron or scheduled tasks on servers

## Decision

We will run long-running jobs in a workflow engine.

_Add the reasons this answer fits your organization._

## Consequences

- Multi-step jobs keep their state and resume after failures.
- It is another platform to learn and operate.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/background-jobs).
