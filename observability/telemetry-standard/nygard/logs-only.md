# Emit structured logs without distributed tracing

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should applications emit traces and telemetry?

How applications produce telemetry decides how easily a request can be traced across services and how locked in the monitoring tool becomes. A shared standard keeps instrumentation consistent.

**Options considered:**

- OpenTelemetry
- The monitoring vendor's agent or SDK
- Structured logs only (chosen)

## Decision

We will emit structured logs without distributed tracing.

_Add the reasons this answer fits your organization._

## Consequences

- Instrumentation stays simple.
- Following a request across services is slow during incidents.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/telemetry-standard).
