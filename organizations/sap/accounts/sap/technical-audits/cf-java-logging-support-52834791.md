# SAP/cf-java-logging-support

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/cf-java-logging-support
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-03T14:33:20+00:00

## Project purpose

**Warning: The main branch was force-pushed on October 30th, 2025.**

## Why this project is used

The Java Logging Support for Cloud Foundry supports the creation of structured log messages and the collection of request metrics

## Core features

- Make up your mind which features you actually need.: Make up your mind which features you actually need.
  - Evidence: README.md#Features and dependencies
- Adjust your Maven dependencies accordingly.: Adjust your Maven dependencies accordingly.
  - Evidence: README.md#Features and dependencies
- Pick your favorite logging implementation.: Pick your favorite logging implementation.
  - Evidence: README.md#Features and dependencies
- Adjust your logging configuration accordingly.: Adjust your logging configuration accordingly.
  - Evidence: README.md#Features and dependencies

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: assertj-core, build-helper-maven-plugin, buildnumber-maven-plugin, central-publishing-maven-plugin, cf-java-logging-support-bom, cf-java-logging-support-core, cf-java-logging-support-log4j2, cf-java-logging-support-logback, cf-java-logging-support-opentelemetry-agent-extension, cf-java-logging-support-parent, cf-java-logging-support-servlet, cf-java-logging-support-servlet-dynlog-jwt, exec-maven-plugin, jackson-bom, jackson-core, jackson-jr-objects, jmh-core, jmh-generator-annprocess, junit-jupiter-api, junit-jupiter-params, kotlin-stdlib, log4j-api, log4j-core, log4j-slf4j2-impl, logback-classic, maven-compiler-plugin, maven-enforcer-plugin, maven-gpg-plugin, maven-jar-plugin, maven-javadoc-plugin, maven-shade-plugin, maven-source-plugin, maven-surefire-plugin, mockito-core, mockito-junit-jupiter, okhttp, opentelemetry-bom, opentelemetry-bom-alpha, opentelemetry-cloudfoundry-resources, opentelemetry-exporter-otlp, opentelemetry-sdk-common, opentelemetry-sdk-extension-autoconfigure, slf4j-api, system-stubs-jupiter
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cf-java-logging-support-core/src/main/java/com/sap/hcp/cf/logging/common/converter/LineWriter.java, cf-java-logging-support-core/src/main/java/com/sap/hcp/cf/logging/common/converter/StacktraceLines.java, cf-java-logging-support-core/src/main/java/com/sap/hcp/cf/logging/common/customfields/CustomField.java, cf-java-logging-support-core/src/main/java/com/sap/hcp/cf/logging/common/Defaults.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP/cf-java-logging-support/blob/main/README.md
- README SHA: ec93bec5d992cdc3e2bc893a07219b6f77944dde
- Manifests: pom.xml, cf-java-logging-support-bom/pom.xml, cf-java-logging-support-core/pom.xml, cf-java-logging-support-log4j2/pom.xml, cf-java-logging-support-logback/pom.xml, cf-java-logging-support-opentelemetry-agent-extension/pom.xml
- Sampled source files: cf-java-logging-support-core/src/main/java/com/sap/hcp/cf/logging/common/converter/LineWriter.java, cf-java-logging-support-core/src/main/java/com/sap/hcp/cf/logging/common/converter/StacktraceLines.java, cf-java-logging-support-core/src/main/java/com/sap/hcp/cf/logging/common/customfields/CustomField.java, cf-java-logging-support-core/src/main/java/com/sap/hcp/cf/logging/common/Defaults.java
- Git tree state: captured
- Evidence fingerprint: 295a28cd9d4ea61157889f6e4cc7886ab8f3314473d3870c843b5a067f62aa6d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
