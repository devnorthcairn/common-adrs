# How should services authenticate to databases and other services?

Services need to prove who they are to each other without people handling credentials. The approach decides how many secrets exist, who can see them and how leaks are contained.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Managed or workload identities | There are no secrets to store or rotate. | Every target service must support identity-based access. | [Nygard](nygard/managed-identity.md) · [MADR](madr/managed-identity.md) |
| Short-lived tokens from a secrets platform | Credentials expire quickly, limiting the damage if they leak. | It depends on the secrets platform being available. | [Nygard](nygard/short-lived-tokens.md) · [MADR](madr/short-lived-tokens.md) |
| Keys and passwords kept in a secrets store | It works with almost any service. | Secrets need rotating and can still leak through logs or configuration. | [Nygard](nygard/stored-secrets.md) · [MADR](madr/stored-secrets.md) |
| Mutual TLS certificates | Every connection is authenticated and encrypted. | Issuing and rotating certificates needs automation. | [Nygard](nygard/mutual-tls.md) · [MADR](madr/mutual-tls.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/workload-identity), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Identity and access](../README.md)
