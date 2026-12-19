# How should people get administrator access to production?

Administrator access to production is the most valuable target for attackers and the easiest way to cause outages by mistake. A clear rule balances safety with the ability to respond to incidents.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Just-in-time elevation with approval | Nobody holds standing admin rights, and every elevation is logged. | Urgent fixes wait on approval unless break-glass access is planned. | [Nygard](nygard/just-in-time.md) · [MADR](madr/just-in-time.md) |
| Separate admin accounts | Everyday accounts can't change production, limiting damage from phishing. | Admin accounts still hold standing rights. | [Nygard](nygard/separate-admin-accounts.md) · [MADR](madr/separate-admin-accounts.md) |
| Changes only through pipelines | Every change is reviewed, repeatable and recorded. | Investigating live incidents needs a separate, controlled route. | [Nygard](nygard/pipeline-only.md) · [MADR](madr/pipeline-only.md) |
| Standing access for named engineers | Incidents can be handled immediately. | A compromised account has full access, and audits are harder. | [Nygard](nygard/standing-access.md) · [MADR](madr/standing-access.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/privileged-access), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Identity and access](../README.md)
