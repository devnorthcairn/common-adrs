# How should we issue and renew TLS certificates?

Expired certificates are a common, avoidable cause of outages. A shared approach decides who is responsible for renewal and how it is automated.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Our hosting platform manages them | Certificates renew automatically with nothing to track. | Custom or wildcard needs may not be supported everywhere. | [Nygard](nygard/platform-managed-certs.md) · [MADR](madr/platform-managed-certs.md) |
| Automated ACME issuance | Free, short-lived certificates renew without anyone remembering. | Each place certificates are used needs automation set up. | [Nygard](nygard/acme-automation.md) · [MADR](madr/acme-automation.md) |
| Bought from a certificate authority and installed by hand | We get the validation levels some customers or partners expect. | Expiry is tracked by people, and missed renewals cause outages. | [Nygard](nygard/commercial-ca.md) · [MADR](madr/commercial-ca.md) |
| Kept in a key vault with automatic renewal | Certificates are stored, renewed and audited in one place. | Every service must be able to read certificates from the vault. | [Nygard](nygard/central-vault.md) · [MADR](madr/central-vault.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/certificate-management), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Security](../README.md)
