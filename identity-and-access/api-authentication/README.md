# How should clients authenticate to our APIs?

API authentication decides who can call an API and how easily credentials can be leaked or revoked. Using one approach across APIs simplifies clients, gateways and audits.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| OAuth 2.0 access tokens | Access is scoped, short-lived and tied to an identity provider. | Clients need to handle token requests and refresh. | [Nygard](nygard/oauth-tokens.md) · [MADR](madr/oauth-tokens.md) |
| API keys | Keys are simple for clients to use. | Keys are long-lived and easy to leak, so they need rotation and limits. | [Nygard](nygard/api-keys.md) · [MADR](madr/api-keys.md) |
| Client certificates (mutual TLS) | Authentication is strong and happens at the connection. | Issuing and renewing certificates for every client is work. | [Nygard](nygard/client-certificates.md) · [MADR](madr/client-certificates.md) |
| Network restrictions only | There are no credentials for clients to manage. | Anyone on the allowed network can call the API. | [Nygard](nygard/network-only.md) · [MADR](madr/network-only.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/api-authentication), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Identity and access](../README.md)
