# How should we define and change infrastructure?

Infrastructure created by hand drifts, is hard to review and is slow to recreate. Defining it as code makes changes reviewable, repeatable and auditable.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Terraform | We use one language across providers, with a large module ecosystem. | We must manage Terraform state securely and keep provider versions current. | [Nygard](nygard/terraform.md) · [MADR](madr/terraform.md) |
| OpenTofu | We get Terraform-compatible tooling under an open-source license. | Some newer Terraform features and commercial integrations may lag or differ. | [Nygard](nygard/opentofu.md) · [MADR](madr/opentofu.md) |
| Bicep | We get first-class Azure support with no state file to manage. | Bicep only covers Azure, so other platforms need different tooling. | [Nygard](nygard/bicep.md) · [MADR](madr/bicep.md) |
| AWS CloudFormation or CDK | We get native AWS support, and CDK lets us use general-purpose languages. | These tools only cover AWS, so other platforms need different tooling. | [Nygard](nygard/cloudformation-cdk.md) · [MADR](madr/cloudformation-cdk.md) |
| Pulumi | We write infrastructure in general-purpose languages across providers. | We depend on Pulumi's state management service or run our own backend. | [Nygard](nygard/pulumi.md) · [MADR](madr/pulumi.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/infrastructure-as-code), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Hosting and infrastructure](../README.md)
