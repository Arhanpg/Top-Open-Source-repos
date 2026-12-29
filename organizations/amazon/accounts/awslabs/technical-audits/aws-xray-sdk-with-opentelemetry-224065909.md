# awslabs/aws-xray-sdk-with-opentelemetry

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-xray-sdk-with-opentelemetry
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-29T21:35:18+00:00

## Project purpose

The purpose of this repository is to serve as the central location for the development of the AWS X-Ray SDK for Java that is compatible with the OpenTelemetry API currently under development. Our goal is to enable usage of both AWS X-Ray APIs and OpenTelemetry APIs within the same trace and enable usage of OpenTelemetry contrib integrations with AWS X-Ray. This enables open experimentation and sharing of ideas between these overlapping customer segments.

## Why this project is used

AWS X-Ray SDK with support for OpenTelemetry

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle build file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: sdk/src/main/java/com/amazonaws/xray/opentelemetry/tracing/EntitySpan.java, sdk/src/main/java/com/amazonaws/xray/opentelemetry/tracing/EntitySpanBuilder.java, sdk/src/main/java/com/amazonaws/xray/opentelemetry/tracing/metadata/EntityMetadata.java, sdk/src/main/java/com/amazonaws/xray/opentelemetry/tracing/metadata/EntityMetadataEvent.java

## Setup and usage

- Getting Started: See It In Action - Sample App
- Getting Started With Maven: https://aws.oss.sonatype.org/content/repositories/snapshots
- Getting Started With Maven: aws-xray-sdk-opentelemetry
- Getting Started with Gradle: url 'https://aws.oss.sonatype.org/content/repositories/snapshots'
- Getting Started with Gradle: runtimeOnly('com.amazonaws:aws-xray-sdk-opentelemetry:0.1.0-SNAPSHOT')

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-xray-sdk-with-opentelemetry/blob/master/README.md
- README SHA: a625b5ce14e1a0142a279e4eff939f88152ba55f
- Manifests: build.gradle, sdk/build.gradle
- Sampled source files: sdk/src/main/java/com/amazonaws/xray/opentelemetry/tracing/EntitySpan.java, sdk/src/main/java/com/amazonaws/xray/opentelemetry/tracing/EntitySpanBuilder.java, sdk/src/main/java/com/amazonaws/xray/opentelemetry/tracing/metadata/EntityMetadata.java, sdk/src/main/java/com/amazonaws/xray/opentelemetry/tracing/metadata/EntityMetadataEvent.java
- Git tree state: captured
- Evidence fingerprint: e877ed9a5b5e1578d9a4a200be9f100a595e6b985047138b522da0c7507dad5d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
