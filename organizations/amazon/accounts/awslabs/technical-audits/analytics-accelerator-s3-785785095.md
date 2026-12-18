# awslabs/analytics-accelerator-s3

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/analytics-accelerator-s3
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T00:04:46+00:00

## Project purpose

The Analytics Accelerator Library for Amazon S3 helps you accelerate access to Amazon S3 data from your applications. This open-source solution reduces processing times and compute costs for your data analytics workloads.

## Why this project is used

Analytics Accelerator Library for Amazon S3 is an open source library that accelerates data access from client applications to Amazon S3.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle Kotlin build file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: common/src/main/java/software/amazon/s3/analyticsaccelerator/common/ConnectorConfiguration.java, common/src/main/java/software/amazon/s3/analyticsaccelerator/common/Metrics.java, common/src/main/java/software/amazon/s3/analyticsaccelerator/common/ObjectRange.java, common/src/main/java/software/amazon/s3/analyticsaccelerator/common/Preconditions.java

## Setup and usage

- Getting Started: You can use Analytics Accelerator Library for Amazon S3 either as a standalone library or with Hadoop library and Spark engine.
- Getting Started: For Spark engine, it also supports Iceberg's open table format as well as S3 Table Buckets.
- Getting Started: Integrations with Hadoop and Iceberg are turned off by default. We describe how to enable Analytics Accelerator Library for Amazon S3 below.
- Standalone Usage: To get started, import the library dependency from Maven into your project:
- Standalone Usage: software.amazon.s3.analyticsaccelerator
- Standalone Usage: analyticsaccelerator-s3
- Standalone Usage: Then, initialize the library S3SeekableInputStreamFactory
- Standalone Usage: S3AsyncClient crtClient = S3CrtAsyncClient.builder().maxConcurrency(600).build();

## Limitations and caveats

- Security: If you discover a potential security issue in this project we ask that you notify Amazon Web Services (AWS) Security via our vulnerability reporting page. Do **not** create a public GitHub issue.

## Evidence and provenance

- README: https://github.com/awslabs/analytics-accelerator-s3/blob/main/README.md
- README SHA: 736dcd2a3e11aaeb4b66b2012481047c8fdaf312
- Manifests: buildSrc/build.gradle.kts, common/build.gradle.kts, input-stream/build.gradle.kts, object-client/build.gradle.kts
- Sampled source files: common/src/main/java/software/amazon/s3/analyticsaccelerator/common/ConnectorConfiguration.java, common/src/main/java/software/amazon/s3/analyticsaccelerator/common/Metrics.java, common/src/main/java/software/amazon/s3/analyticsaccelerator/common/ObjectRange.java, common/src/main/java/software/amazon/s3/analyticsaccelerator/common/Preconditions.java
- Git tree state: captured
- Evidence fingerprint: a823a355dc71126b4a62e716989a45064184cd705fd468f98bbc91125d9cc6c7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
