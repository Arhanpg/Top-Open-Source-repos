# awslabs/aws-embedded-metrics-java

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-embedded-metrics-java
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:56:59+00:00

## Project purpose

Generate CloudWatch metrics embedded within structured log events. The embedded metrics will be extracted so that you can visualize and alarm on them for real-time incident detection. This allows you to monitor aggregated values while preserving the detailed log event context that generates them.

## Why this project is used

Amazon CloudWatch Embedded Metric Format Client Library

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle build file, Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: canarytests/agent/src/main/java/emf/canary/CanaryTestApp.java, canarytests/agent/src/main/java/emf/canary/ECSRunnable.java, src/integration-test/java/software/amazon/cloudwatchlogs/emf/EMFIntegrationTestHelper.java, src/integration-test/java/software/amazon/cloudwatchlogs/emf/MetricsLoggerIntegrationTest.java

## Setup and usage

- Usage: To use a metric logger, you need to manually create and flush the logger.
- Usage: import software.amazon.cloudwatchlogs.emf.logger.MetricsLogger;
- Usage: import software.amazon.cloudwatchlogs.emf.model.DimensionSet;
- Usage: import software.amazon.cloudwatchlogs.emf.model.Unit;
- Usage: public static void main(String[] args) {
- Usage: MetricsLogger metrics = new MetricsLogger();
- Usage: metrics.putDimensions(DimensionSet.of("Service", "Aggregator"));
- Usage: metrics.putMetric("ProcessingLatency", 100, Unit.MILLISECONDS, StorageResolution.STANDARD);

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-embedded-metrics-java/blob/master/README.md
- README SHA: 8342e39c4622eee0df95a0f131aa9701432b61c3
- Manifests: build.gradle, canarytests/agent/build.gradle, canarytests/agent/Dockerfile, examples/agent/build.gradle, examples/ecs-firelens/build.gradle, examples/ecs-firelens/Dockerfile
- Sampled source files: canarytests/agent/src/main/java/emf/canary/CanaryTestApp.java, canarytests/agent/src/main/java/emf/canary/ECSRunnable.java, src/integration-test/java/software/amazon/cloudwatchlogs/emf/EMFIntegrationTestHelper.java, src/integration-test/java/software/amazon/cloudwatchlogs/emf/MetricsLoggerIntegrationTest.java
- Git tree state: captured
- Evidence fingerprint: 5e80fd0648cb589c127b6ff7fa8132306c8235f5ce14f6bfbc52b3737bc85044

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
