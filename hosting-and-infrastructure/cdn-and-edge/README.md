# Which service should deliver web content at the edge?

A content delivery network speeds up pages for distant users and shields origin servers from traffic spikes and attacks. It often also handles TLS and DNS, so the choice reaches beyond caching.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Cloudflare | We get a global network with DNS, caching and DDoS protection together. | Traffic and configuration sit with a provider outside our cloud. | [Nygard](nygard/cloudflare.md) · [MADR](madr/cloudflare.md) |
| Our cloud provider's CDN | It integrates with our hosting, identity and billing. | Features vary by provider and may lag specialist networks. | [Nygard](nygard/cloud-cdn.md) · [MADR](madr/cloud-cdn.md) |
| Akamai | We get a very large, mature delivery network with enterprise support. | It costs more and takes more effort to configure than simpler services. | [Nygard](nygard/akamai.md) · [MADR](madr/akamai.md) |
| Fastly | We get fast cache purging and programmable edge logic. | Advanced configuration needs specialist skills. | [Nygard](nygard/fastly.md) · [MADR](madr/fastly.md) |
| Serve directly from our hosting | There is one less service to manage. | Users far from our region see slower pages, and we absorb all traffic. | [Nygard](nygard/no-cdn.md) · [MADR](madr/no-cdn.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/cdn-and-edge), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Hosting and infrastructure](../README.md)
