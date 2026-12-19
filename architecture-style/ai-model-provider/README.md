# Which provider should supply AI models for our products?

AI features send product data to a model provider, so the choice affects privacy, cost, quality and contracts. A shared provider lets teams reuse evaluation, safety and spend controls.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Microsoft Foundry | Models run under our Azure agreements, regions and controls. | Model choice and release timing follow what Azure offers. | [Nygard](nygard/microsoft-foundry.md) · [MADR](madr/microsoft-foundry.md) |
| Amazon Bedrock | Several model families are available under our AWS agreements. | Features vary by model and region. | [Nygard](nygard/aws-bedrock.md) · [MADR](madr/aws-bedrock.md) |
| Google Vertex AI | Models are available under our Google Cloud agreements and controls. | It ties AI workloads to Google Cloud. | [Nygard](nygard/google-vertex.md) · [MADR](madr/google-vertex.md) |
| A model vendor's own API | New models and features usually arrive there first. | Data handling, contracts and regions need separate review. | [Nygard](nygard/model-vendor-direct.md) · [MADR](madr/model-vendor-direct.md) |
| Self-hosted open-weight models | Data stays entirely in our environment. | We need GPUs, tuning skills and our own safety controls. | [Nygard](nygard/self-hosted-models.md) · [MADR](madr/self-hosted-models.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/ai-model-provider), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Architecture style](../README.md)
