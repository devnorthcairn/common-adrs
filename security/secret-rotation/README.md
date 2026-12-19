# How often should we rotate secrets and keys?

Secrets such as passwords, API keys and connection strings leak through logs, code and people leaving. Rotating them limits how long a leak is useful, but only if applications handle the change.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Automatically, every few days or weeks | A leaked secret stops working quickly. | Every application must pick up new secrets without a restart or release. | [Nygard](nygard/automatic-short.md) · [MADR](madr/automatic-short.md) |
| On a fixed schedule, such as every 90 days | Rotation is predictable and easy to audit. | Manual rotation is error-prone and can cause outages. | [Nygard](nygard/scheduled.md) · [MADR](madr/scheduled.md) |
| Avoid secrets with managed identities | There is little left to rotate or leak. | Not every service or tool supports managed identities. | [Nygard](nygard/avoid-secrets.md) · [MADR](madr/avoid-secrets.md) |
| Only when a secret may be exposed | There is no routine rotation work. | Leaks that go unnoticed leave secrets usable indefinitely. | [Nygard](nygard/on-incident.md) · [MADR](madr/on-incident.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/secret-rotation), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Security](../README.md)
