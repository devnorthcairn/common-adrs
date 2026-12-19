---
status: accepted
date: YYYY-MM-DD
---

# Use Apache Kafka for messaging and events

## Context and Problem Statement

Which messaging or event platform should we use?

Asynchronous messaging lets systems communicate without waiting on each other. Choosing one platform keeps delivery guarantees, monitoring and failure handling consistent.

## Considered Options

* Apache Kafka
* RabbitMQ
* Azure Service Bus
* Amazon SQS and SNS
* Google Cloud Pub/Sub

## Decision Outcome

Chosen option: "Apache Kafka", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because we get a durable, high-throughput event log that consumers can replay
* Bad, because running Kafka, even as a managed service, needs specialist skills

## Pros and Cons of the Options

### Apache Kafka

* Good, because we get a durable, high-throughput event log that consumers can replay
* Bad, because running Kafka, even as a managed service, needs specialist skills

### RabbitMQ

* Good, because we get flexible routing and mature, well-understood queues
* Bad, because very high volumes and long-term event retention are not its strengths

### Azure Service Bus

* Good, because we get managed queues and topics with sessions and dead-lettering
* Bad, because it ties messaging to Azure

### Amazon SQS and SNS

* Good, because we get simple, highly scalable managed queues and notifications
* Bad, because ordering and replay are limited compared with an event log

### Google Cloud Pub/Sub

* Good, because we get managed, global publish and subscribe with little to operate
* Bad, because it ties messaging to Google Cloud

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/messaging).
