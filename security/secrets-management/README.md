# Where should we keep secrets such as passwords, keys and connection strings?

Secrets in code, configuration files or chat are a common cause of breaches. A single, audited store makes access, rotation and leaver processes manageable.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Azure Key Vault | Secrets are encrypted, access-controlled and audited, with managed identity access from Azure. | Workloads outside Azure need extra set-up to read them. | [Nygard](nygard/azure-key-vault.md) · [MADR](madr/azure-key-vault.md) |
| AWS Secrets Manager | Secrets are encrypted, access-controlled and can rotate automatically. | Costs are per secret, and access outside AWS needs extra set-up. | [Nygard](nygard/aws-secrets-manager.md) · [MADR](madr/aws-secrets-manager.md) |
| Google Secret Manager | Secrets are encrypted, versioned and controlled by Google Cloud IAM. | Workloads outside Google Cloud need extra set-up to read them. | [Nygard](nygard/google-secret-manager.md) · [MADR](madr/google-secret-manager.md) |
| HashiCorp Vault | We get one secrets platform across clouds, with dynamic short-lived credentials. | We must run Vault securely or pay for the managed service. | [Nygard](nygard/hashicorp-vault.md) · [MADR](madr/hashicorp-vault.md) |
| CI/CD platform secrets | Secrets are simple to use in pipelines with nothing extra to run. | Rotation, auditing and access by running applications are limited. | [Nygard](nygard/pipeline-secrets.md) · [MADR](madr/pipeline-secrets.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/secrets-management), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Security](../README.md)
