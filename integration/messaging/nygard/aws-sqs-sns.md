# Use Amazon SQS and SNS for messaging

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
- Amazon SQS and SNS (chosen)
- Google Cloud Pub/Sub

## Decision

We will use Amazon SQS and SNS for messaging.

_Add the reasons this answer fits your organization._

## Consequences

- We get simple, highly scalable managed queues and notifications.
- Ordering and replay are limited compared with an event log.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/messaging).
