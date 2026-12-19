# How should we separate customers' data in shared applications?

Shared applications must keep each customer's data separate. The isolation model affects security, cost, operations and what customers can be promised.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Shared database with a tenant column | It is the cheapest and simplest to operate at scale. | Every query must filter by tenant, so mistakes can expose data. | [Nygard](nygard/shared-with-tenant-id.md) · [MADR](madr/shared-with-tenant-id.md) |
| Shared database with row-level security | The database enforces tenant isolation even if code forgets. | Policies add complexity and must be tested carefully. | [Nygard](nygard/row-level-security.md) · [MADR](madr/row-level-security.md) |
| A database per tenant | Isolation, backups and data residency per tenant are straightforward. | Schema changes and operations multiply with every tenant. | [Nygard](nygard/database-per-tenant.md) · [MADR](madr/database-per-tenant.md) |
| A full deployment per tenant | Tenants are completely isolated and can be customized. | Cost and operational effort grow with every customer. | [Nygard](nygard/deployment-per-tenant.md) · [MADR](madr/deployment-per-tenant.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/multi-tenancy), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Architecture style](../README.md)
