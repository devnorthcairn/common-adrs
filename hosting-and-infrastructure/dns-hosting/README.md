# Where should we host our public DNS zones?

Public DNS is a single point of failure for every service a customer reaches. Hosting it deliberately keeps changes controlled, auditable and resilient.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Our cloud provider's DNS | Records can be managed as code with the rest of our infrastructure. | DNS shares a provider with our hosting, so one outage can affect both. | [Nygard](nygard/cloud-dns.md) · [MADR](madr/cloud-dns.md) |
| Cloudflare | We get fast, resilient DNS alongside CDN and security features. | DNS sits outside our main cloud account and its access controls. | [Nygard](nygard/cloudflare-dns.md) · [MADR](madr/cloudflare-dns.md) |
| Our domain registrar | It is simple and usually included with the domain. | Automation, auditing and resilience are often limited. | [Nygard](nygard/registrar-dns.md) · [MADR](madr/registrar-dns.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/dns-hosting), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Hosting and infrastructure](../README.md)
