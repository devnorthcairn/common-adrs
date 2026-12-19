# How should staff prove who they are when signing in?

Stolen passwords are behind most account compromises. Agreeing how staff prove their identity sets the baseline every system and supplier must support.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Phishing-resistant methods | Passkeys or security keys block most account takeover attacks. | Some devices and legacy apps need extra set-up or replacement. | [Nygard](nygard/phishing-resistant.md) · [MADR](madr/phishing-resistant.md) |
| Authenticator app with number matching | It is strong, familiar and works on any smartphone. | Determined phishing can still trick some users. | [Nygard](nygard/authenticator-app.md) · [MADR](madr/authenticator-app.md) |
| Text message or phone call codes | It works for almost everyone with little training. | Codes can be intercepted or redirected, so protection is weaker. | [Nygard](nygard/sms-or-call.md) · [MADR](madr/sms-or-call.md) |
| Extra checks only when risk is high | Most sign-ins are smooth. | Protection depends on risk detection, which can miss attacks. | [Nygard](nygard/risk-based.md) · [MADR](madr/risk-based.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/multi-factor-authentication), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Identity and access](../README.md)
