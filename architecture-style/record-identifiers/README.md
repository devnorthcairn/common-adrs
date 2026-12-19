# What kind of identifiers should our records use?

Identifier format affects database performance, how data can be merged or synchronized, and what identifiers reveal in URLs. Changing it later means migrating every reference.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Auto-incrementing integers | Identifiers are small, fast to index and easy to read. | They reveal how many records exist and clash when data is merged. | [Nygard](nygard/integers.md) · [MADR](madr/integers.md) |
| Random UUIDs | Identifiers can be created anywhere without clashing. | Random values index less efficiently and are hard to read. | [Nygard](nygard/random-uuids.md) · [MADR](madr/random-uuids.md) |
| Time-ordered UUIDs or ULIDs | Identifiers are unique anywhere and index efficiently. | They reveal roughly when a record was created. | [Nygard](nygard/ordered-uuids.md) · [MADR](madr/ordered-uuids.md) |
| Natural keys from the data | Identifiers mean something to people. | Real-world values change, and changing a key ripples through related data. | [Nygard](nygard/natural-keys.md) · [MADR](madr/natural-keys.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/record-identifiers), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Architecture style](../README.md)
