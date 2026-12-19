# Who should manage the keys that encrypt stored data?

Almost all platforms encrypt data at rest, but who controls the keys decides who can ultimately read it. Some customers and regulators require organizations to hold their own keys.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| The platform, automatically | Data is encrypted at rest with nothing for us to manage. | We can't revoke the provider's access to the keys ourselves. | [Nygard](nygard/platform-managed.md) · [MADR](madr/platform-managed.md) |
| Us, in our key vault | We control key rotation and can revoke access. | Losing or disabling a key makes data unreadable, so key management must be robust. | [Nygard](nygard/customer-managed.md) · [MADR](madr/customer-managed.md) |
| Us, in a dedicated hardware security module | Keys never leave hardware we control, meeting strict regulatory needs. | It is expensive and specialized to run. | [Nygard](nygard/hsm-held.md) · [MADR](madr/hsm-held.md) |
| Depends on data sensitivity | Extra control is spent only where it matters. | We need data classified to know which rule applies. | [Nygard](nygard/by-sensitivity.md) · [MADR](madr/by-sensitivity.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/encryption-keys), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Security](../README.md)
