# Where should technical documentation live?

Documentation is only useful if people can find it and trust that it is current. A single home stops the same topic being documented in several places.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| In the code repository | Docs are reviewed and versioned with the code they describe. | Non-developers find it harder to read and contribute. | [Nygard](nygard/docs-in-repo.md) · [MADR](madr/docs-in-repo.md) |
| Confluence | Anyone can find and edit pages with rich formatting. | Pages drift from the code because they aren't reviewed with it. | [Nygard](nygard/confluence.md) · [MADR](madr/confluence.md) |
| SharePoint or Loop | Docs sit in Microsoft 365 alongside other company content. | Code samples, diagrams and versioning are clumsy. | [Nygard](nygard/sharepoint-loop.md) · [MADR](madr/sharepoint-loop.md) |
| Notion | Pages are flexible and pleasant to write. | Access control and structure need discipline as it grows. | [Nygard](nygard/notion.md) · [MADR](madr/notion.md) |
| A developer portal | Docs, service ownership and APIs are found in one catalogue. | Running a portal takes ongoing platform effort. | [Nygard](nygard/developer-portal.md) · [MADR](madr/developer-portal.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/documentation-home), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Ways of working](../README.md)
