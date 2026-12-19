# Where should we keep the prompts our applications use?

Prompts shape how AI features behave, so changing one is like changing code. Where they live decides how changes are reviewed, tested and rolled back.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| In code, versioned with the app | Prompt changes are reviewed and tested like any code. | Changing a prompt needs a release. | [Nygard](nygard/in-code.md) · [MADR](madr/in-code.md) |
| In a prompt management tool | Prompts can be tested, compared and changed without a release. | It adds a tool, and changes can bypass normal review. | [Nygard](nygard/prompt-tool.md) · [MADR](madr/prompt-tool.md) |
| In configuration | Prompts can change without a release using existing tooling. | Configuration changes need their own review and rollback. | [Nygard](nygard/configuration.md) · [MADR](madr/configuration.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/prompt-management), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Architecture style](../README.md)
