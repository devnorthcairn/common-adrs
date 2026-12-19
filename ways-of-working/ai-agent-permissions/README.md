# What should AI agents be allowed to do on their own?

AI agents can take actions such as changing code, data or settings. Deciding how much they can do unsupervised sets the balance between productivity and the risk of mistakes or misuse.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Read and suggest only | Nothing changes without a person acting. | People still do all the work of applying changes. | [Nygard](nygard/suggest-only.md) · [MADR](madr/suggest-only.md) |
| Act with approval for each action | Agents save effort while people stay in control. | Frequent approvals can turn into rubber-stamping. | [Nygard](nygard/approve-each-action.md) · [MADR](madr/approve-each-action.md) |
| Act freely in test environments only | Agents can work quickly where mistakes are cheap. | Promoting their work to production still needs people. | [Nygard](nygard/test-environments.md) · [MADR](madr/test-environments.md) |
| Act on their own within set limits | Routine work happens without waiting for people. | Limits, logging and the ability to undo actions must be in place first. | [Nygard](nygard/within-limits.md) · [MADR](madr/within-limits.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/ai-agent-permissions), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Ways of working](../README.md)
