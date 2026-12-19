# What should we use to automate business workflows?

Automating repetitive business tasks saves time, but unmanaged automations become hidden dependencies. A shared tool keeps them visible, secure and owned.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Power Automate | Flows integrate with Microsoft 365 and hundreds of connectors. | Premium connectors and governance add cost and effort. | [Nygard](nygard/power-automate.md) · [MADR](madr/power-automate.md) |
| A SaaS automation service | Business users can connect SaaS apps quickly. | Costs grow with task volume, and data passes through another vendor. | [Nygard](nygard/zapier-make.md) · [MADR](madr/zapier-make.md) |
| n8n | We can self-host it and keep data in-house. | We run, secure and upgrade it ourselves. | [Nygard](nygard/n8n.md) · [MADR](madr/n8n.md) |
| Custom services | Automation follows normal engineering practices. | Each workflow needs developer time. | [Nygard](nygard/custom-services.md) · [MADR](madr/custom-services.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/workflow-automation), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Architecture style](../README.md)
