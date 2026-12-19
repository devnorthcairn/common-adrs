# Which style should we use for APIs between systems?

A shared API style makes services easier to consume, document, secure and test. Mixing styles without a reason increases the tooling and skills each team needs.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| REST described with OpenAPI | APIs are widely understood, cacheable and easy to call from any client. | Clients may need several calls or receive more data than they need. | [Nygard](nygard/rest-openapi.md) · [MADR](madr/rest-openapi.md) |
| GraphQL | Clients fetch exactly the data they need in one request. | Caching, rate limiting and query cost control need extra work. | [Nygard](nygard/graphql.md) · [MADR](madr/graphql.md) |
| gRPC | We get fast, strongly typed calls between services. | Browsers and third parties can't call it directly without a gateway. | [Nygard](nygard/grpc.md) · [MADR](madr/grpc.md) |
| Events and messages | Systems stay loosely coupled and can work while others are down. | Flows are harder to trace, and data is only eventually consistent. | [Nygard](nygard/event-driven.md) · [MADR](madr/event-driven.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/api-style), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Integration](../README.md)
