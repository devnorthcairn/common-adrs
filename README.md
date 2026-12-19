# Common ADRs

143 ready-made architecture decision records (ADRs) for the decisions most software teams make, from choosing a cloud provider to classifying incident severity.

Each question lists the usual answers with the upside and the catch of each, and a ready-to-edit ADR for every answer in both the [Nygard](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) and [MADR](https://adr.github.io/madr/) formats.

## How to use

1. Find your question below.
2. Open the ADR for the answer your team chose, in the format you use.
3. Copy it into your repository (for example `docs/adr/0007-cloud-provider.md`), set the date and replace the reasons placeholder with your own.

## Questions

Questions most teams face come first in each area.

### [Hosting and infrastructure](hosting-and-infrastructure/)

- [Which cloud provider should we use?](hosting-and-infrastructure/cloud-provider/)
- [How should we run application workloads?](hosting-and-infrastructure/compute-model/)
- [How should we define and change infrastructure?](hosting-and-infrastructure/infrastructure-as-code/)
- [Which environments should changes pass through before production?](hosting-and-infrastructure/environments/)
- [Which platform should run our on-premises virtual machines?](hosting-and-infrastructure/on-premises-virtualization/)
- [How should we connect on-premises networks to the cloud?](hosting-and-infrastructure/hybrid-connectivity/)
- [Which regions should we run workloads and store data in?](hosting-and-infrastructure/hosting-regions/)
- [How quickly should critical systems recover, and how much data can we lose?](hosting-and-infrastructure/recovery-targets/)
- [How should we organize cloud accounts or subscriptions?](hosting-and-infrastructure/cloud-account-structure/)
- [Where should we store container images?](hosting-and-infrastructure/container-registry/)
- [Which service should deliver web content at the edge?](hosting-and-infrastructure/cdn-and-edge/)
- [Where should we host our public DNS zones?](hosting-and-infrastructure/dns-hosting/)
- [How should we recover if we lose a whole region or data center?](hosting-and-infrastructure/disaster-recovery/)
- [How should critical services stay up if a server or zone fails?](hosting-and-infrastructure/high-availability/)
- [How should applications scale to meet demand?](hosting-and-infrastructure/scaling/)
- [How should we handle changes that would cause downtime?](hosting-and-infrastructure/maintenance-windows/)
- [How should we keep cloud spending under control?](hosting-and-infrastructure/cloud-cost-controls/)
- [How should we buy cloud capacity?](hosting-and-infrastructure/cloud-capacity-purchasing/)
- [How should we keep non-production environments affordable?](hosting-and-infrastructure/non-production-costs/)
- [How should we name cloud resources?](hosting-and-infrastructure/resource-naming/)
- [Where should applications store uploaded files and documents?](hosting-and-infrastructure/file-storage/)

### [Data](data/)

- [Which database should we use for transactional data?](data/primary-database/)
- [Which platform should we use for analytics and reporting data?](data/analytics-platform/)
- [How should we back up and recover data?](data/backup-and-recovery/)
- [How should we move and transform data for analytics?](data/data-integration/)
- [Which tool should we use for dashboards and reports?](data/bi-tool/)
- [How should we change database schemas?](data/schema-migrations/)
- [What should we use for application caching?](data/caching/)
- [What should power search in our applications?](data/search-engine/)
- [How long should we keep personal and operational data?](data/data-retention/)
- [How should we model data for analytics?](data/data-modelling-approach/)
- [How should we handle requests to see or delete personal data?](data/personal-data-requests/)

### [Identity and access](identity-and-access/)

- [Which identity provider should staff sign in with?](identity-and-access/workforce-identity-provider/)
- [How should staff prove who they are when signing in?](identity-and-access/multi-factor-authentication/)
- [How should people get administrator access to production?](identity-and-access/privileged-access/)
- [How should customers and external users sign in?](identity-and-access/customer-identity/)
- [How should services authenticate to databases and other services?](identity-and-access/workload-identity/)
- [How should applications decide what each user is allowed to do?](identity-and-access/authorization-model/)
- [How often should we review access to systems?](identity-and-access/access-reviews/)
- [How should clients authenticate to our APIs?](identity-and-access/api-authentication/)

### [Integration](integration/)

- [Which style should we use for APIs between systems?](integration/api-style/)
- [Which messaging or event platform should we use?](integration/messaging/)
- [What should sit in front of our APIs to secure and manage them?](integration/api-gateway/)
- [How should we version APIs that others depend on?](integration/api-versioning/)
- [What should we use to connect business applications and SaaS products?](integration/integration-platform/)
- [How should we run scheduled and background jobs?](integration/background-jobs/)
- [How should our APIs report errors?](integration/api-error-format/)
- [How should we document our APIs?](integration/api-documentation/)
- [How should our applications send email and notifications?](integration/email-and-notifications/)

### [Delivery and operations](delivery-and-operations/)

- [Where should we host source code?](delivery-and-operations/source-control/)
- [Which tool should build, test and deploy our code?](delivery-and-operations/ci-cd/)
- [How should we branch and merge code?](delivery-and-operations/branching-strategy/)
- [Where should teams plan and track their work?](delivery-and-operations/work-tracking/)
- [How should people be alerted and incidents coordinated?](delivery-and-operations/incident-management/)
- [How should we balance our automated tests?](delivery-and-operations/test-strategy/)
- [How should we keep dependencies up to date?](delivery-and-operations/dependency-updates/)
- [How should we release new versions to production?](delivery-and-operations/deployment-strategy/)
- [How should we turn features on and off without deploying?](delivery-and-operations/feature-flags/)
- [How often should we release to production?](delivery-and-operations/release-cadence/)
- [How should we number releases?](delivery-and-operations/versioning-scheme/)
- [Which tool should we use for browser end-to-end tests?](delivery-and-operations/end-to-end-testing/)
- [Where should applications get their configuration?](delivery-and-operations/application-configuration/)
- [Where should we publish and cache shared code packages?](delivery-and-operations/package-registry/)
- [How should we test performance under load?](delivery-and-operations/load-testing/)
- [How should we test that systems survive failures?](delivery-and-operations/resilience-testing/)
- [What test coverage should code changes meet?](delivery-and-operations/test-coverage/)
- [How should we check the quality of our AI features?](delivery-and-operations/ai-evaluation/)
- [How should we classify the severity of incidents?](delivery-and-operations/incident-severity/)
- [How should we tell people what changed in a release?](delivery-and-operations/release-notes/)

### [Security](security/)

- [Where should we keep secrets such as passwords, keys and connection strings?](security/secrets-management/)
- [Which security standard should we align with?](security/security-framework/)
- [How quickly should we apply security patches?](security/patching-policy/)
- [What data can staff put into AI tools?](security/ai-tool-data/)
- [How should we keep an audit trail of who did what?](security/audit-logging/)
- [How should we scan code and dependencies for vulnerabilities?](security/dependency-and-code-scanning/)
- [Who should manage the keys that encrypt stored data?](security/encryption-keys/)
- [How should we issue and renew TLS certificates?](security/certificate-management/)
- [How should we protect public web applications from attacks?](security/web-application-firewall/)
- [How often should our systems be penetration tested?](security/penetration-testing/)
- [How should we classify data by sensitivity?](security/data-classification/)
- [Where can our AI features send customer data?](security/ai-feature-data/)
- [How often should we rotate secrets and keys?](security/secret-rotation/)

### [Observability](observability/)

- [Which tools should we use for logs, metrics and alerts?](observability/logging-and-monitoring/)
- [How should applications emit traces and telemetry?](observability/telemetry-standard/)
- [How should we capture and triage application errors?](observability/error-tracking/)
- [How should we check that services are up from a user's point of view?](observability/synthetic-monitoring/)
- [How should we set reliability targets for services?](observability/service-level-objectives/)
- [How long should we keep logs and telemetry?](observability/log-retention/)
- [How should we measure how people use our products?](observability/product-analytics/)
- [What format should application logs use?](observability/log-format/)

### [Architecture style](architecture-style/)

- [How should our applications be structured?](architecture-style/application-architecture/)
- [Which language and runtime should we use for back-end services?](architecture-style/backend-language/)
- [Which framework should we use for web front ends?](architecture-style/frontend-framework/)
- [How should we build mobile apps?](architecture-style/mobile-approach/)
- [How should we separate customers' data in shared applications?](architecture-style/multi-tenancy/)
- [Which provider should supply AI models for our products?](architecture-style/ai-model-provider/)
- [Which component library should our web interfaces use?](architecture-style/ui-component-library/)
- [How should application code read and write the database?](architecture-style/data-access/)
- [What should we use to build internal business apps?](architecture-style/low-code-platform/)
- [What should we use to automate business workflows?](architecture-style/workflow-automation/)
- [How should services handle failures in the services they call?](architecture-style/failure-handling/)
- [How should we protect services from traffic spikes and abuse?](architecture-style/rate-limiting/)
- [How much should we depend on one cloud provider's services?](architecture-style/provider-dependence/)
- [How should web front ends manage application state?](architecture-style/state-management/)
- [How should we style web interfaces?](architecture-style/styling-approach/)
- [Where should our web pages be rendered?](architecture-style/web-rendering/)
- [Which browsers should our web apps support?](architecture-style/browser-support/)
- [How should we support multiple languages?](architecture-style/localization/)
- [How should we store dates and times?](architecture-style/date-time-storage/)
- [What kind of identifiers should our records use?](architecture-style/record-identifiers/)
- [How should our AI features use our own data?](architecture-style/ai-own-data/)
- [Where should we keep the prompts our applications use?](architecture-style/prompt-management/)

### [Ways of working](ways-of-working/)

- [Where should technical documentation live?](ways-of-working/documentation-home/)
- [How should significant technical designs be reviewed?](ways-of-working/architecture-review/)
- [When should work count as done?](ways-of-working/definition-of-done/)
- [Which accessibility standard should our products meet?](ways-of-working/accessibility-standard/)
- [How should code changes be reviewed before they merge?](ways-of-working/code-review/)
- [How should code be split across repositories?](ways-of-working/repository-structure/)
- [How should teams organize their work?](ways-of-working/delivery-method/)
- [How should we keep code style consistent?](ways-of-working/code-style/)
- [How should we approve adopting a new technology?](ways-of-working/new-technology-adoption/)
- [Where should teams chat and collaborate day to day?](ways-of-working/team-communication/)
- [How long should our sprints be?](ways-of-working/sprint-length/)
- [How should we estimate work?](ways-of-working/estimation/)
- [How should we organize on-call support?](ways-of-working/on-call/)
- [Which format should we use for architecture decision records?](ways-of-working/adr-format/)
- [How should the team keep in sync day to day?](ways-of-working/team-sync/)
- [How often should we hold retrospectives?](ways-of-working/retrospectives/)
- [How should we make time for technical debt?](ways-of-working/technical-debt/)
- [Who should own each service in production?](ways-of-working/service-ownership/)
- [How far ahead should we plan work?](ways-of-working/planning-horizon/)
- [How should we choose between building and buying software?](ways-of-working/build-or-buy/)
- [Which open-source licenses can we use in our software?](ways-of-working/open-source-licenses/)
- [How should we track software licenses and subscriptions?](ways-of-working/license-tracking/)
- [How should we contribute to open-source projects?](ways-of-working/open-source-contribution/)
- [How should we keep design consistent across products?](ways-of-working/design-consistency/)
- [How should we test product changes with users?](ways-of-working/product-experiments/)
- [How should we write commit messages?](ways-of-working/commit-messages/)
- [Which package manager should JavaScript projects use?](ways-of-working/javascript-package-manager/)
- [How should engineers use AI coding assistants?](ways-of-working/ai-coding-assistants/)
- [When should people review AI-generated content before it is used?](ways-of-working/ai-output-review/)
- [What should AI agents be allowed to do on their own?](ways-of-working/ai-agent-permissions/)
- [How should we onboard new engineers?](ways-of-working/engineer-onboarding/)

## Browse online

The same questions, with search, are in the [Decided ADR library](https://decisionrecords.app/adr).

## Decide it with your team

If your team hasn't agreed yet, [Decided](https://decisionrecords.app) runs a short session where everyone ranks the answers, then drafts the ADR from the result. It's free in the browser and also available as a Microsoft Teams app.

## Suggesting changes

These files are generated from the catalogue behind Decided, so please suggest a correction, a missing answer or a new question in an issue rather than editing the files directly.

## License

[CC BY 4.0](LICENSE.md): you can copy and adapt these ADRs for any purpose, including commercially, as long as you credit "Common ADRs by Decided (https://decisionrecords.app)".
