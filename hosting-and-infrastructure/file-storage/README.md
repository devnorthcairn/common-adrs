# Where should applications store uploaded files and documents?

Where files are stored affects cost, performance, backup and who can reach them. Moving large amounts of stored files later is slow, so the choice tends to stick.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Cloud object storage | Storage is cheap, durable and scales without limit. | Access control and links to files need careful design. | [Nygard](nygard/object-storage.md) · [MADR](madr/object-storage.md) |
| In the database | Files are backed up and secured with the rest of the data. | The database grows quickly and becomes slower and costlier. | [Nygard](nygard/database.md) · [MADR](madr/database.md) |
| Network file shares | Existing tools and people can open files directly. | Shares are harder to scale and secure for applications. | [Nygard](nygard/file-shares.md) · [MADR](madr/file-shares.md) |
| A document management system | Versioning, retention and permissions come built in. | Applications depend on its APIs and licensing. | [Nygard](nygard/document-management.md) · [MADR](madr/document-management.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/file-storage), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Hosting and infrastructure](../README.md)
