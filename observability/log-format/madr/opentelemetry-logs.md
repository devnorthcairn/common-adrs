---
status: accepted
date: YYYY-MM-DD
---

# Write application logs as OpenTelemetry log records

## Context and Problem Statement

What format should application logs use?

Log format decides how quickly problems can be found across services and whether logs can feed alerts and dashboards. Agreeing standard fields, such as correlation IDs, matters as much as the format.

## Considered Options

* Structured JSON
* OpenTelemetry log records
* Plain text lines

## Decision Outcome

Chosen option: "OpenTelemetry log records", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because logs link to traces and work with many back ends
* Bad, because it needs OpenTelemetry set up in every service

## Pros and Cons of the Options

### Structured JSON

* Good, because logs are easy to search, filter and turn into metrics
* Bad, because raw logs are harder for people to read without tools

### OpenTelemetry log records

* Good, because logs link to traces and work with many back ends
* Bad, because it needs OpenTelemetry set up in every service

### Plain text lines

* Good, because logs are easy to read in a terminal
* Bad, because searching and analyzing them across services is slow and unreliable

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/log-format).
