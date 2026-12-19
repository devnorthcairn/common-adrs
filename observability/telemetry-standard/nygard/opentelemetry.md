# Emit traces and telemetry with OpenTelemetry

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should applications emit traces and telemetry?

How applications produce telemetry decides how easily a request can be traced across services and how locked in the monitoring tool becomes. A shared standard keeps instrumentation consistent.

**Options considered:**

- OpenTelemetry (chosen)
- The monitoring vendor's agent or SDK
- Structured logs only

## Decision

We will emit traces and telemetry with OpenTelemetry.

_Add the reasons this answer fits your organization._

## Consequences

- Instrumentation is vendor-neutral, so we can change back-ends later.
- Some libraries and signals are less mature than vendor agents.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/telemetry-standard).
