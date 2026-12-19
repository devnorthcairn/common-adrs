# How should we protect public web applications from attacks?

Public applications face automated attacks and traffic floods. A web application firewall and DDoS protection add a shared layer of defense in front of every service.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| A WAF at our CDN or edge provider | Attacks are blocked before they reach our infrastructure. | Rules need tuning to avoid blocking real users. | [Nygard](nygard/cdn-waf.md) · [MADR](madr/cdn-waf.md) |
| Our cloud provider's WAF | It integrates with our load balancers and monitoring. | Protection only covers traffic that goes through that provider. | [Nygard](nygard/cloud-waf.md) · [MADR](madr/cloud-waf.md) |
| Secure coding and rate limits in the application | There's no extra layer to configure or pay for. | Large attacks reach our services directly. | [Nygard](nygard/app-level-only.md) · [MADR](madr/app-level-only.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/web-application-firewall), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Security](../README.md)
