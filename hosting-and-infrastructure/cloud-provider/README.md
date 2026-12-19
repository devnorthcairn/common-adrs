# Which cloud provider should we use?

Most new systems are hosted on a public cloud platform, and the choice of provider shapes the managed services, skills and contracts available. A shared default stops each team choosing separately and fragmenting operations, security and cost management.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Amazon Web Services | We get the broadest range of managed services and regions. | Skills, tooling and cost management are built around AWS.<br>Moving workloads to another provider later will take real effort. | [Nygard](nygard/aws.md) · [MADR](madr/aws.md) |
| Microsoft Azure | We integrate closely with Microsoft 365, Entra ID and existing Microsoft licensing. | Skills, tooling and cost management are built around Azure.<br>Moving workloads to another provider later will take real effort. | [Nygard](nygard/azure.md) · [MADR](madr/azure.md) |
| Google Cloud | We get strong data, analytics and Kubernetes services. | Skills, tooling and cost management are built around Google Cloud.<br>Moving workloads to another provider later will take real effort. | [Nygard](nygard/google-cloud.md) · [MADR](madr/google-cloud.md) |
| Oracle Cloud | Oracle databases and licenses run well with fewer licensing surprises. | The wider ecosystem of third-party tools and skills is smaller. | [Nygard](nygard/oracle-cloud.md) · [MADR](madr/oracle-cloud.md) |
| More than one provider | We can pick the best service per workload and reduce reliance on one vendor. | We run several sets of tooling, skills, security policies and bills.<br>Cross-provider networking and data transfer add cost and complexity. | [Nygard](nygard/multi-cloud.md) · [MADR](madr/multi-cloud.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/cloud-provider), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Hosting and infrastructure](../README.md)
