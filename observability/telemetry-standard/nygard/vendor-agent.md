# Emit traces and telemetry with our monitoring vendor's agent

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should applications emit traces and telemetry?

How applications produce telemetry decides how easily a request can be traced across services and how locked in the monitoring tool becomes. A shared standard keeps instrumentation consistent.

**Options considered:**

- OpenTelemetry
- The monitoring vendor's agent or SDK (chosen)
- Structured logs only

## Decision

We will emit traces and telemetry with our monitoring vendor's agent.

_Add the reasons this answer fits your organization._

## Consequences

- We get the deepest features of our chosen tool with little effort.
- Changing monitoring vendor means re-instrumenting applications.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/telemetry-standard).
