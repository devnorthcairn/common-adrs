# How should customers and external users sign in?

Customer sign-in affects security, user experience and how personal data is held. Using one approach across products avoids repeated security work and gives customers a consistent experience.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Microsoft Entra External ID | Customer identity sits alongside our Microsoft tenant and tooling. | Branding and user journeys follow what the service supports. | [Nygard](nygard/entra-external-id.md) · [MADR](madr/entra-external-id.md) |
| Auth0 | We get flexible sign-in flows and social logins with little code. | Costs grow with active users and premium features. | [Nygard](nygard/auth0.md) · [MADR](madr/auth0.md) |
| Amazon Cognito | We get low-cost customer identity that integrates with AWS services. | Customising sign-in journeys takes more effort than with dedicated identity products. | [Nygard](nygard/cognito.md) · [MADR](madr/cognito.md) |
| Firebase Authentication | Sign-in for web and mobile apps is quick to set up. | Enterprise features such as fine-grained administration are limited. | [Nygard](nygard/firebase-auth.md) · [MADR](madr/firebase-auth.md) |
| Keycloak | We keep full control over customer identity data and flows. | We own hosting, scaling, security patches and availability. | [Nygard](nygard/keycloak.md) · [MADR](madr/keycloak.md) |
| Built into the application | We have complete control over the experience. | We take on password storage, account recovery and security risk ourselves. | [Nygard](nygard/built-in.md) · [MADR](madr/built-in.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/customer-identity), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Identity and access](../README.md)
