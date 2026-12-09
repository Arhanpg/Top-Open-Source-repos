# aws-ia/cloudformation-newrelic-resource-providers

- Company: Amazon
- Account: aws-ia
- Repository: https://github.com/aws-ia/cloudformation-newrelic-resource-providers
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T19:17:21+00:00

## Project purpose

This collection of [AWS CloudFormation resource types][1] allow NewRelic to be controlled using [AWS CloudFormation][2].

## Why this project is used

NewRelic CFN Registry resource

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: assertj-core, awaitility, aws-cloudformation-rpdk-java-plugin, build-helper-maven-plugin, cloudformation-newrelic-parent, common-newrelic-cloudformation-utils, commons-lang3, exec-maven-plugin, jacoco-maven-plugin, junit-jupiter, log4j-api, log4j-core, log4j-slf4j-impl, lombok, maven-compiler-plugin, maven-resources-plugin, maven-shade-plugin, maven-surefire-plugin, mockito-core, mockito-junit-jupiter, newrelic-agent-configuration-handler, newrelic-alert-alertspolicy, newrelic-alert-notificationchannel-handler, newrelic-alert-nrqlconditionstatic-handler
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: common-newrelic-cloudformation-utils/src/main/java/aws/cfn/resources/shared/AbstractCombinedResourceHandler.java, common-newrelic-cloudformation-utils/src/main/java/aws/cfn/resources/shared/HandlerMixins.java, NewRelic-Agent-Configuration/src/main/java/com/newrelic/aws/cfn/resources/agent/configuration/AgentConfigurationResourceHandler.java, NewRelic-Agent-Configuration/src/main/java/com/newrelic/aws/cfn/resources/agent/configuration/CallbackContext.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-ia/cloudformation-newrelic-resource-providers/blob/main/README.md
- README SHA: 0d05a6476b46e004ddc4b2fd1836c8ab6ef6395b
- Manifests: pom.xml, common-newrelic-cloudformation-utils/pom.xml, NewRelic-Agent-Configuration/pom.xml, NewRelic-Alert-AlertsPolicy/pom.xml, NewRelic-Alert-NotificationChannel/pom.xml, NewRelic-Alert-NrqlConditionStatic/pom.xml
- Sampled source files: common-newrelic-cloudformation-utils/src/main/java/aws/cfn/resources/shared/AbstractCombinedResourceHandler.java, common-newrelic-cloudformation-utils/src/main/java/aws/cfn/resources/shared/HandlerMixins.java, NewRelic-Agent-Configuration/src/main/java/com/newrelic/aws/cfn/resources/agent/configuration/AgentConfigurationResourceHandler.java, NewRelic-Agent-Configuration/src/main/java/com/newrelic/aws/cfn/resources/agent/configuration/CallbackContext.java
- Git tree state: captured
- Evidence fingerprint: 4350ae0b1b6ab82ac0f8689e92fc654f5b9cce91fab61432390c1d2fdcd00bd5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
