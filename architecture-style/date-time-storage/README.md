# How should we store dates and times?

Inconsistent date and time handling causes subtle bugs around time zones and clock changes. A shared rule for storage and display avoids each service solving it differently.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| In UTC, converted for display | Times compare and sort correctly across servers and regions. | The user's original time zone is lost unless stored separately. | [Nygard](nygard/utc.md) · [MADR](madr/utc.md) |
| In UTC with the original time zone | Times compare correctly and can still be shown as the user entered them. | Every date field needs a second value kept in step. | [Nygard](nygard/utc-plus-zone.md) · [MADR](madr/utc-plus-zone.md) |
| As local time with its UTC offset | The local time and the exact moment are both kept in one value. | Offsets don't capture daylight-saving rules for future times. | [Nygard](nygard/with-offset.md) · [MADR](madr/with-offset.md) |
| In local time without a zone | It is simple when everything happens in one time zone. | Times become ambiguous around clock changes or with users in other zones. | [Nygard](nygard/local-time.md) · [MADR](madr/local-time.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/date-time-storage), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Architecture style](../README.md)
