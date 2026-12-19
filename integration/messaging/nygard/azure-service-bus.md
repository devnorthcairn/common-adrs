# Use Azure Service Bus for messaging

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which messaging or event platform should we use?

Asynchronous messaging lets systems communicate without waiting on each other. Choosing one platform keeps delivery guarantees, monitoring and failure handling consistent.

**Options considered:**

- Apache Kafka
- RabbitMQ
- Azure Service Bus (chosen)
- Amazon SQS and SNS
- Google Cloud Pub/Sub

## Decision

We will use Azure Service Bus for messaging.

_Add the reasons this answer fits your organization._

## Consequences

- We get managed queues and topics with sessions and dead-lettering.
- It ties messaging to Azure.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/messaging).
