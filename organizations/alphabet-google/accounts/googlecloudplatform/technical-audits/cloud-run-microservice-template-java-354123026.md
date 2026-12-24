# GoogleCloudPlatform/cloud-run-microservice-template-java

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloud-run-microservice-template-java
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:46:02+00:00

## Project purpose

A template repository for a Cloud Run microservice, written in Java.

## Why this project is used

A template repository for a Cloud Run microservice, written in Java.

## Core features

- **Spring Boot**: Web server framework: **Spring Boot**: Web server framework
  - Evidence: README.md#Features
- **Jib Maven Plugin**: Tooling to build production-ready container images from source code and without a Dockerfile: **Jib Maven Plugin**: Tooling to build production-ready container images from source code and without a Dockerfile
  - Evidence: README.md#Features
- **SIGTERM handler**: Catch termination signal for cleanup before Cloud Run stops the container: **SIGTERM handler**: Catch termination signal for cleanup before Cloud Run stops the container
  - Evidence: README.md#Features
- **Service metadata**: Access service metadata, project Id and region, at runtime: **Service metadata**: Access service metadata, project Id and region, at runtime
  - Evidence: README.md#Features
- **Local development utilities**: Auto-restart with changes and prettify logs: **Local development utilities**: Auto-restart with changes and prettify logs
  - Evidence: README.md#Features
- **Structured logging w/ Log Correlation**: JSON formatted logger, parsable by Cloud Logging, with automatic correlation of container logs to a request log.: **Structured logging w/ Log Correlation**: JSON formatted logger, parsable by Cloud Logging, with automatic correlation of container logs to a request log.
  - Evidence: README.md#Features
- **Unit and System tests**: Basic unit and system tests setup for the microservice: **Unit and System tests**: Basic unit and system tests setup for the microservice
  - Evidence: README.md#Features

## Technology stack

- Languages: Java, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: checkstyle, jib-maven-plugin, junit-vintage-engine, logback-jackson, maven-checkstyle-plugin, microservice-template, okhttp, spring-boot-devtools, spring-boot-maven-plugin, spring-boot-starter-parent, spring-boot-starter-test, spring-boot-starter-web, spring-cloud-dependencies, spring-cloud-gcp-starter, spring-cloud-gcp-starter-logging
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/cloudrun/microservicetemplate/MicroserviceController.java, src/main/java/com/cloudrun/microservicetemplate/MicroserviceTemplateApplication.java, src/main/java/com/cloudrun/microservicetemplate/util/Metadata.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloud-run-microservice-template-java/blob/main/README.md
- README SHA: 778f71fecb1fb51193dccfb1b62ad17279ad866a
- Manifests: pom.xml
- Sampled source files: src/main/java/com/cloudrun/microservicetemplate/MicroserviceController.java, src/main/java/com/cloudrun/microservicetemplate/MicroserviceTemplateApplication.java, src/main/java/com/cloudrun/microservicetemplate/util/Metadata.java
- Git tree state: captured
- Evidence fingerprint: f7536f0769918e099fcbc4c60b91c9148c8a3fcc49c959d618adf5bc4080d52e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
