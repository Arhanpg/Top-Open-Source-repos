# awslabs/aws-appflow-custom-connector-java

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-appflow-custom-connector-java
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:23:26+00:00

## Project purpose

Amazon AppFlow is a fully managed integration service that enables you to securely transfer data between Software-as-a-Service (SaaS) applications like Salesforce, SAP, Zendesk, Slack, and ServiceNow, and AWS services like Amazon S3 and Amazon Redshift, in just a few clicks. With AppFlow, you can run data flows at enterprise scale at the frequency you choose - on a schedule, in response to a business event, or on demand. You can configure data transformation capabilities like filtering and validation to generate rich, ready-to-use data as part of the flow itself, without additional steps. AppFlow automatically encrypts data in motion, and it allows users to restrict data from flowing over the public internet for SaaS applications that are integrated with AWS PrivateLink, reducing exposure to security threats. For more details about AppFlow, see https://aws.amazon.com/appflow/.

## Why this project is used

Amazon AppFlow is a fully managed integration service that enables you to securely transfer data between Software-as-a-Service (SaaS) applications like Salesforce, SAP, Zendesk, Slack, and ServiceNow, and AWS services like Amazon S3 and Amazon Redshift, in just a few clicks. With AppFlow, you can run data flows at enterprise scale at the frequency you choose - on a schedule, in response to a business event, or on demand. You can configure data transformation capabilities like filtering and validation to generate rich, ready-to-use data as part of the flow itself, without additional steps. AppFlow automatically encrypts data in motion, and it allows users to restrict data from flowing over the public internet for SaaS applications that are integrated with AWS PrivateLink, reducing exposure to security threats. For more details about AppFlow, see https://aws.amazon.com/appflow/.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, ANTLR, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: antlr4-maven-plugin, antlr4-runtime, aws-appflow-custom-connector, aws-custom-connector-integ-test, aws-custom-connector-queryfilter, aws-custom-connector-sdk, aws-java-sdk-appflow, aws-java-sdk-lambda, aws-java-sdk-licensemanager, aws-java-sdk-s3, aws-java-sdk-secretsmanager, aws-lambda-java-core, aws-lambda-java-log4j2, aws-lambda-java-runtime-interface-client, aws-secretsmanager-caching-java, commons-collections4, commons-lang3, custom-connector-example, gson, guava, httpclient, httpcore, jackson-annotations, jackson-core, jackson-databind, jackson-datatype-guava, jackson-datatype-jdk8, jackson-datatype-jsr310, json, jsr305, junit-jupiter, junit-platform-surefire-provider, license-maven-plugin, log4j-api, log4j-core, log4j-slf4j18-impl, maven-checkstyle-plugin, maven-compiler-plugin, maven-dependency-plugin, maven-failsafe-plugin, maven-gpg-plugin, maven-javadoc-plugin, maven-shade-plugin, maven-shade-plugin.log4j2-cachefile-transformer, maven-source-plugin, maven-surefire-plugin, mockito-all, mockito-junit-jupiter, nexus-staging-maven-plugin, testng, value
- Build/package tools: Docker build configuration, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: custom-connector-example/src/main/java/com/amazonaws/appflow/custom/connector/example/client/HttpClient.java, custom-connector-example/src/main/java/com/amazonaws/appflow/custom/connector/example/configuration/ConnectorSettingKey.java, custom-connector-example/src/main/java/com/amazonaws/appflow/custom/connector/example/configuration/SalesforceConnectorConfiguration.java, custom-connector-example/src/main/java/com/amazonaws/appflow/custom/connector/example/configuration/SupportedSalesforceVersion.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-appflow-custom-connector-java/blob/main/README.md
- README SHA: 413310f55cdc24392210fd7af0de636cbb4b7551
- Manifests: pom.xml, custom-connector-example/Dockerfile, custom-connector-example/pom.xml, custom-connector-integ-test/pom.xml, custom-connector-queryfilter/pom.xml, custom-connector-sdk/pom.xml
- Sampled source files: custom-connector-example/src/main/java/com/amazonaws/appflow/custom/connector/example/client/HttpClient.java, custom-connector-example/src/main/java/com/amazonaws/appflow/custom/connector/example/configuration/ConnectorSettingKey.java, custom-connector-example/src/main/java/com/amazonaws/appflow/custom/connector/example/configuration/SalesforceConnectorConfiguration.java, custom-connector-example/src/main/java/com/amazonaws/appflow/custom/connector/example/configuration/SupportedSalesforceVersion.java
- Git tree state: captured
- Evidence fingerprint: 1eb94aeed0a3b9053c36f7c075df2d81b9c6599437bb8645e5366a4604158333

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
