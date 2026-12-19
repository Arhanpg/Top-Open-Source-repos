# aws/aws-kinesisanalytics-runtime

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-kinesisanalytics-runtime
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T14:37:07+00:00

## Project purpose

This library can be used to access externalised KDA Flink application properties at runtime. See the [documentation][aws-documentation] for a guide on how to configure properties in your KDA application.

## Why this project is used

This library contains the Kinesis Analytics stream processing runtime configuration classes.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: assertj-core, aws-kinesisanalytics-runtime, flink-core, flink-shaded-jackson, junit-jupiter, maven-compiler-plugin
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/amazonaws/services/kinesisanalytics/flink/serialization/POJODeserializationSchema.java, src/main/java/com/amazonaws/services/kinesisanalytics/runtime/ConfigConstants.java, src/main/java/com/amazonaws/services/kinesisanalytics/runtime/KinesisAnalyticsRuntime.java, src/main/java/com/amazonaws/services/kinesisanalytics/runtime/models/PropertyGroup.java

## Setup and usage

- Quickstart: Access properties configured via the AWS Console/SDK using:
- Quickstart: Properties properties = KinesisAnalyticsRuntime.getApplicationProperties().get("app-group");
- Quickstart: String inputStreamName = properties.getProperty("inputStreamName");
- Quickstart: String outputStreamName = properties.getProperty("outputStreamName");

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-kinesisanalytics-runtime/blob/master/README.md
- README SHA: ae6c7038d2991883bcdc7f7910d747cd2e4e2403
- Manifests: pom.xml
- Sampled source files: src/main/java/com/amazonaws/services/kinesisanalytics/flink/serialization/POJODeserializationSchema.java, src/main/java/com/amazonaws/services/kinesisanalytics/runtime/ConfigConstants.java, src/main/java/com/amazonaws/services/kinesisanalytics/runtime/KinesisAnalyticsRuntime.java, src/main/java/com/amazonaws/services/kinesisanalytics/runtime/models/PropertyGroup.java
- Git tree state: captured
- Evidence fingerprint: 427b0be4d866854ff2419453e9630e75c3f642cf17753d9a7a93c65dfd01dbd7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
