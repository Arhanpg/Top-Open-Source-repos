# GoogleCloudPlatform/cloud-run-kafka-scaler

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloud-run-kafka-scaler
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:39:06+00:00

## Project purpose

> [!WARNING] > > **This project is no longer actively developed or maintained.** > > Please check out cloud-run-external-metrics-autoscaling if you'd like to scale your Kafka consumers running on GCP Cloud Run.

## Why this project is used

Buildable container image for horizontally scaling Kafka consumers running on Cloud Run

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Starlark, HCL, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/google/cloud/run/kafkascaler/clients/CloudMonitoringClientWrapper.java, src/main/java/com/google/cloud/run/kafkascaler/clients/CloudRunClientWrapper.java, src/main/java/com/google/cloud/run/kafkascaler/clients/CloudRunMetadataClient.java, src/main/java/com/google/cloud/run/kafkascaler/clients/CloudTasksClientWrapper.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloud-run-kafka-scaler/blob/main/README.md
- README SHA: c367e444a469d1eb3ca15cd55e26d3c4bf3f32f8
- Manifests: Dockerfile, examples/Dockerfile
- Sampled source files: src/main/java/com/google/cloud/run/kafkascaler/clients/CloudMonitoringClientWrapper.java, src/main/java/com/google/cloud/run/kafkascaler/clients/CloudRunClientWrapper.java, src/main/java/com/google/cloud/run/kafkascaler/clients/CloudRunMetadataClient.java, src/main/java/com/google/cloud/run/kafkascaler/clients/CloudTasksClientWrapper.java
- Git tree state: captured
- Evidence fingerprint: cb5b3ab1944295607cb05a996fd2d473fa4fd3ca70c3734127e8ed88658e0cce

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
