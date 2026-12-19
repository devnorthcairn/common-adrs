# Use Google Cloud Pub/Sub for messaging

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which messaging or event platform should we use?

Asynchronous messaging lets systems communicate without waiting on each other. Choosing one platform keeps delivery guarantees, monitoring and failure handling consistent.

**Options considered:**

- Apache Kafka
- RabbitMQ
- Azure Service Bus
- Amazon SQS and SNS
- Google Cloud Pub/Sub (chosen)

## Decision

We will use Google Cloud Pub/Sub for messaging.

_Add the reasons this answer fits your organization._

## Consequences

- We get managed, global publish and subscribe with little to operate.
- It ties messaging to Google Cloud.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/messaging).
