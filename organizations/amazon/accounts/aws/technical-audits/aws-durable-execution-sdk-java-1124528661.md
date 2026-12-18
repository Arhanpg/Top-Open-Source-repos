# aws/aws-durable-execution-sdk-java

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-durable-execution-sdk-java
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T00:01:46+00:00

## Project purpose

Build resilient, long-running AWS Lambda functions that automatically checkpoint progress and resume after failures. Durable functions can run for up to one year while you pay only for active compute time.

## Why this project is used

Java SDK for AWS Lambda Durable Functions

## Core features

- **Automatic Checkpointing** – Progress is saved after each step; failures resume from the last checkpoint: **Automatic Checkpointing** – Progress is saved after each step; failures resume from the last checkpoint
  - Evidence: README.md#Key Features
- **Cost-Effective Waits** – Suspend execution for minutes, hours, or days without compute charges: **Cost-Effective Waits** – Suspend execution for minutes, hours, or days without compute charges
  - Evidence: README.md#Key Features
- **Configurable Retries** – Built-in retry strategies with exponential backoff and jitter: **Configurable Retries** – Built-in retry strategies with exponential backoff and jitter
  - Evidence: README.md#Key Features
- **Replay Safety** – Functions deterministically resume from checkpoints after interruptions: **Replay Safety** – Functions deterministically resume from checkpoints after interruptions
  - Evidence: README.md#Key Features
- **Type Safety** – Full generic type support for step results: **Type Safety** – Full generic type support for step results
  - Evidence: README.md#Key Features
- **Data-Driven Concurrency** – Apply a function across a collection with map(), with per-item error isolation and configurable completion criteria: **Data-Driven Concurrency** – Apply a function across a collection with map(), with per-item error isolation and configurable completion criteria
  - Evidence: README.md#Key Features

## Technology stack

- Languages: Java, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: apache-client, aws-durable-execution-sdk-java, aws-durable-execution-sdk-java-conformance-tests, aws-durable-execution-sdk-java-conformance-tests-otel, aws-durable-execution-sdk-java-conformance-tests-telemetry, aws-durable-execution-sdk-java-coverage-report, aws-durable-execution-sdk-java-examples, aws-durable-execution-sdk-java-integration-tests, aws-durable-execution-sdk-java-parent, aws-durable-execution-sdk-java-plugin-otel, aws-durable-execution-sdk-java-plugin-telemetry-exporter, aws-durable-execution-sdk-java-testing, aws-lambda-java-core, aws-lambda-java-log4j2, bom, central-publishing-maven-plugin, cloudwatchlogs, dynamodb, flatten-maven-plugin, jackson-bom, jackson-databind, jacoco-maven-plugin, junit-jupiter, log4j-core, log4j-layout-template-json, log4j-slf4j2-impl, log4j-transform-maven-shade-plugin-extensions, maven-compiler-plugin, maven-dependency-plugin, maven-gpg-plugin, maven-javadoc-plugin, maven-shade-plugin, maven-source-plugin, maven-surefire-plugin, mockito-core, opentelemetry-sdk, slf4j-api, spotless-maven-plugin, sts
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: conformance-tests-otel/src/main/java/software/amazon/lambda/durable/conformance/otel/Otel10WaitForCallback.java, conformance-tests-otel/src/main/java/software/amazon/lambda/durable/conformance/otel/Otel11ChainedInvoke.java, conformance-tests-otel/src/main/java/software/amazon/lambda/durable/conformance/otel/Otel11InvokeTarget.java, conformance-tests-otel/src/main/java/software/amazon/lambda/durable/conformance/otel/Otel12ChildContextFailure.java

## Setup and usage

- Installation: software.amazon.lambda.durable
- Installation: aws-durable-execution-sdk-java

## Limitations and caveats

- Security: See CONTRIBUTING for information about reporting security issues.

## Evidence and provenance

- README: https://github.com/aws/aws-durable-execution-sdk-java/blob/main/README.md
- README SHA: c7e14c3d38d9222a0c62ec0de4fedaa0a81af610
- Manifests: pom.xml, conformance-tests-otel/pom.xml, conformance-tests-telemetry/pom.xml, conformance-tests/pom.xml, coverage-report/pom.xml, examples/pom.xml
- Sampled source files: conformance-tests-otel/src/main/java/software/amazon/lambda/durable/conformance/otel/Otel10WaitForCallback.java, conformance-tests-otel/src/main/java/software/amazon/lambda/durable/conformance/otel/Otel11ChainedInvoke.java, conformance-tests-otel/src/main/java/software/amazon/lambda/durable/conformance/otel/Otel11InvokeTarget.java, conformance-tests-otel/src/main/java/software/amazon/lambda/durable/conformance/otel/Otel12ChildContextFailure.java
- Git tree state: captured
- Evidence fingerprint: f3d72e5ac12831620f901a978833b849f60a920ff83c0b9811189daba30ab595

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
