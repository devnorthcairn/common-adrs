# How should applications decide what each user is allowed to do?

Authorization decides who can see and change what, and errors here are a common cause of data breaches. A shared model makes permissions consistent and auditable across applications.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Roles | Permissions are simple to understand, assign and audit. | Fine-grained or per-record rules lead to many roles. | [Nygard](nygard/rbac.md) · [MADR](madr/rbac.md) |
| Attributes and policies | Rules can use any context, such as department, location or data sensitivity. | Policies are harder to test and explain. | [Nygard](nygard/abac.md) · [MADR](madr/abac.md) |
| Relationships between users and resources | Sharing and ownership models, like folders and teams, are expressed naturally. | It usually needs a dedicated authorization service. | [Nygard](nygard/relationship-based.md) · [MADR](madr/relationship-based.md) |
| Identity provider groups | Access is managed centrally alongside joiners and leavers. | Applications depend on group naming and membership being kept tidy. | [Nygard](nygard/identity-provider-groups.md) · [MADR](madr/identity-provider-groups.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/authorization-model), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Identity and access](../README.md)
