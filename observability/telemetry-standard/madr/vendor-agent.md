---
status: accepted
date: YYYY-MM-DD
---

# Emit traces and telemetry with our monitoring vendor's agent

## Context and Problem Statement

How should applications emit traces and telemetry?

How applications produce telemetry decides how easily a request can be traced across services and how locked in the monitoring tool becomes. A shared standard keeps instrumentation consistent.

## Considered Options

* OpenTelemetry
* The monitoring vendor's agent or SDK
* Structured logs only

## Decision Outcome

Chosen option: "The monitoring vendor's agent or SDK", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because we get the deepest features of our chosen tool with little effort
* Bad, because changing monitoring vendor means re-instrumenting applications

## Pros and Cons of the Options

### OpenTelemetry

* Good, because instrumentation is vendor-neutral, so we can change back-ends later
* Bad, because some libraries and signals are less mature than vendor agents

### The monitoring vendor's agent or SDK

* Good, because we get the deepest features of our chosen tool with little effort
* Bad, because changing monitoring vendor means re-instrumenting applications

### Structured logs only

* Good, because instrumentation stays simple
* Bad, because following a request across services is slow during incidents

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/telemetry-standard).
