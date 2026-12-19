# Which open-source licenses can we use in our software?

Open-source licenses carry obligations, from keeping notices to sharing source code. A clear policy, ideally checked automatically, avoids legal surprises when software is distributed or sold.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Permissive only, such as MIT or Apache 2.0 | Obligations are simple, mostly keeping notices. | Some useful libraries are ruled out. | [Nygard](nygard/permissive-only.md) · [MADR](madr/permissive-only.md) |
| Permissive and weak copyleft, such as LGPL or MPL | More libraries are available. | Changes to weak copyleft libraries may have to be shared. | [Nygard](nygard/permissive-and-weak-copyleft.md) · [MADR](madr/permissive-and-weak-copyleft.md) |
| An approved list kept by legal or security | Legal risk is managed centrally and consistently. | New licenses wait for review before teams can use them. | [Nygard](nygard/approved-list.md) · [MADR](madr/approved-list.md) |
| Any license, with copyleft reviewed first | Teams have the widest choice. | Reviews depend on teams spotting copyleft licenses in their dependencies. | [Nygard](nygard/review-copyleft.md) · [MADR](madr/review-copyleft.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/open-source-licenses), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Ways of working](../README.md)
