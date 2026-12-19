# How should our APIs report errors?

Consistent error responses make APIs easier to use and support, and stop internal details leaking to clients. Agreeing the format early avoids breaking clients to change it later.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Problem Details (RFC 9457) | Clients get a standard, machine-readable error format. | Teams still need to agree error types and how much detail to show. | [Nygard](nygard/problem-details.md) · [MADR](madr/problem-details.md) |
| Our own error format | The format fits exactly what our clients need. | Every client and team has to learn a format nobody else uses. | [Nygard](nygard/own-format.md) · [MADR](madr/own-format.md) |
| Each framework's default | There is nothing to build or agree. | Errors look different from one API to the next. | [Nygard](nygard/framework-defaults.md) · [MADR](madr/framework-defaults.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/api-error-format), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Integration](../README.md)
