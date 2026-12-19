# microsoft/ApplicationInsights-Java-Repros

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/ApplicationInsights-Java-Repros
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T00:01:09+00:00

## Project purpose

Do you have an issue with Application Insights? It may be a bug or a configuration issue. A reproduction example in this repository would make it easier for the Application Insights maintainers to help you!

## Why this project is used

ApplicationInsights-Java-Repros repo is created for Application Insights Java customers who can upload their sample apps for us to reproduce issues.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: EventHubSamplingOverrides, applicationinsights-agent, azure-core-tracing-opentelemetry, azure-messaging-eventhubs, azure-messaging-servicebus, issue-2808, logback-classic, maven, maven-dependency-plugin, maven-resources-plugin, opentelemetry-sdk, slf4j-api, spring-boot-maven-plugin, spring-boot-starter, spring-boot-starter-parent, spring-boot-starter-web, spring-cloud-azure-stream-binder-eventhubs
- Build/package tools: Gradle build file, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: issue-2808/src/main/java/com/example/issue2808/Application.java, EventHubSamplingOverrides/src/main/java/com/example/ExampleApplication.java, EventHubSamplingOverrides/src/main/java/com/example/ExampleController.java, gradle/src/main/java/com/example/demo/app/insights/DemoAppInsightsApplication.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/ApplicationInsights-Java-Repros/blob/main/README.md
- README SHA: eecc7cffd9c775246d2b75dc9a1b49bac13b6c4a
- Manifests: EventHubSamplingOverrides/pom.xml, gradle/build.gradle, issue-2808/pom.xml, maven/pom.xml, SpringBoot3xSupport/build.gradle
- Sampled source files: issue-2808/src/main/java/com/example/issue2808/Application.java, EventHubSamplingOverrides/src/main/java/com/example/ExampleApplication.java, EventHubSamplingOverrides/src/main/java/com/example/ExampleController.java, gradle/src/main/java/com/example/demo/app/insights/DemoAppInsightsApplication.java
- Git tree state: captured
- Evidence fingerprint: 76280d0ead51bbfcfcdf25c625c94b8a3c63b3fcdb5d0d00207d007abd7d2af0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
