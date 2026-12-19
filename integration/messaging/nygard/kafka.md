# Use Apache Kafka for messaging and events

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which messaging or event platform should we use?

Asynchronous messaging lets systems communicate without waiting on each other. Choosing one platform keeps delivery guarantees, monitoring and failure handling consistent.

**Options considered:**

- Apache Kafka (chosen)
- RabbitMQ
- Azure Service Bus
- Amazon SQS and SNS
- Google Cloud Pub/Sub

## Decision

We will use Apache Kafka for messaging and events.

_Add the reasons this answer fits your organization._

## Consequences

- We get a durable, high-throughput event log that consumers can replay.
- Running Kafka, even as a managed service, needs specialist skills.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/messaging).
