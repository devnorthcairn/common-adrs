# How quickly should we apply security patches?

Unpatched software is one of the most common ways attackers get in. A clear patching rule sets expectations for every team and supplier, and many standards require one.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Within set days by severity | Critical issues are fixed fast and minor ones are batched. | We need tracking to prove deadlines are met. | [Nygard](nygard/by-severity.md) · [MADR](madr/by-severity.md) |
| Automatically as soon as available | Exposure windows are as short as possible. | An occasional faulty patch can break systems without warning. | [Nygard](nygard/automatic-updates.md) · [MADR](madr/automatic-updates.md) |
| In a monthly maintenance cycle | Patching is predictable and tested. | Critical vulnerabilities can stay open for weeks unless handled separately. | [Nygard](nygard/monthly-cycle.md) · [MADR](madr/monthly-cycle.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/patching-policy), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Security](../README.md)
