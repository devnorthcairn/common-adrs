# Which identity provider should staff sign in with?

A single identity provider for staff gives one place to grant, review and remove access. It is the basis for single sign-on, multi-factor authentication and leaver processes.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Microsoft Entra ID | Staff use one account across Microsoft 365, Azure and connected apps. | Conditional access and licensing features depend on the Entra plan. | [Nygard](nygard/entra-id.md) · [MADR](madr/entra-id.md) |
| Okta | We get a vendor-neutral identity layer with a large catalogue of app integrations. | It is another subscription to run alongside directory services we may already have. | [Nygard](nygard/okta.md) · [MADR](madr/okta.md) |
| Google Workspace or Cloud Identity | Staff use one account across Google Workspace and connected apps. | Some enterprise and on-premises integrations need extra tooling. | [Nygard](nygard/google.md) · [MADR](madr/google.md) |
| AWS IAM Identity Center | Access to AWS accounts is managed in one place. | It usually still needs a separate directory for non-AWS apps. | [Nygard](nygard/aws-identity-center.md) · [MADR](madr/aws-identity-center.md) |
| Keycloak | We run an open-source identity provider under our own control. | We own its hosting, upgrades, security and availability. | [Nygard](nygard/keycloak.md) · [MADR](madr/keycloak.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/workforce-identity-provider), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Identity and access](../README.md)
