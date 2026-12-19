# What should sit in front of our APIs to secure and manage them?

An API gateway centralizes authentication, throttling and monitoring for APIs. Choosing one approach avoids every team solving the same cross-cutting problems differently.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Our cloud provider's API management | We get managed policies, keys, throttling and a developer portal. | Some tiers are expensive, and configuration ties us to the provider. | [Nygard](nygard/cloud-api-management.md) · [MADR](madr/cloud-api-management.md) |
| Kong | It runs anywhere and has a large plugin ecosystem. | We run it ourselves or pay for the managed service. | [Nygard](nygard/kong.md) · [MADR](madr/kong.md) |
| Apigee | We get full API product management, analytics and monetization. | It costs more and is more than small estates need. | [Nygard](nygard/apigee.md) · [MADR](madr/apigee.md) |
| Ingress controller or reverse proxy | It is simple and cheap for routing and TLS. | Keys, quotas and a developer portal must be built or bought separately. | [Nygard](nygard/ingress-or-proxy.md) · [MADR](madr/ingress-or-proxy.md) |
| Each API handles it directly | There's no extra component in the request path. | Each team re-implements the same controls, inconsistently. | [Nygard](nygard/no-gateway.md) · [MADR](madr/no-gateway.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/api-gateway), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Integration](../README.md)
