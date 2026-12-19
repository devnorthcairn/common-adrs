# Use RabbitMQ for messaging

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which messaging or event platform should we use?

Asynchronous messaging lets systems communicate without waiting on each other. Choosing one platform keeps delivery guarantees, monitoring and failure handling consistent.

**Options considered:**

- Apache Kafka
- RabbitMQ (chosen)
- Azure Service Bus
- Amazon SQS and SNS
- Google Cloud Pub/Sub

## Decision

We will use RabbitMQ for messaging.

_Add the reasons this answer fits your organization._

## Consequences

- We get flexible routing and mature, well-understood queues.
- Very high volumes and long-term event retention are not its strengths.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/messaging).
