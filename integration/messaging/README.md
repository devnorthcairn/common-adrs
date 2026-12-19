# Which messaging or event platform should we use?

Asynchronous messaging lets systems communicate without waiting on each other. Choosing one platform keeps delivery guarantees, monitoring and failure handling consistent.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Apache Kafka | We get a durable, high-throughput event log that consumers can replay. | Running Kafka, even as a managed service, needs specialist skills. | [Nygard](nygard/kafka.md) · [MADR](madr/kafka.md) |
| RabbitMQ | We get flexible routing and mature, well-understood queues. | Very high volumes and long-term event retention are not its strengths. | [Nygard](nygard/rabbitmq.md) · [MADR](madr/rabbitmq.md) |
| Azure Service Bus | We get managed queues and topics with sessions and dead-lettering. | It ties messaging to Azure. | [Nygard](nygard/azure-service-bus.md) · [MADR](madr/azure-service-bus.md) |
| Amazon SQS and SNS | We get simple, highly scalable managed queues and notifications. | Ordering and replay are limited compared with an event log. | [Nygard](nygard/aws-sqs-sns.md) · [MADR](madr/aws-sqs-sns.md) |
| Google Cloud Pub/Sub | We get managed, global publish and subscribe with little to operate. | It ties messaging to Google Cloud. | [Nygard](nygard/google-pubsub.md) · [MADR](madr/google-pubsub.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/messaging), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Integration](../README.md)
