# GoogleCloudPlatform/bigquery-dlp-remote-function

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/bigquery-dlp-remote-function
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T19:21:37+00:00

## Project purpose

*Summary: Learn how to use Remote Functions to de/re-identify data with DLP in BigQuery using SQL.*

## Why this project is used

Use Remote Functions to tokenize data with DLP in BigQuery using SQL

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, HCL
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle build file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/google/cloud/solutions/bqremoteencryptionfn/BigQueryFnCallController.java, src/main/java/com/google/cloud/solutions/bqremoteencryptionfn/BigQueryRemoteFnRequest.java, src/main/java/com/google/cloud/solutions/bqremoteencryptionfn/BigQueryRemoteFnResponse.java, src/main/java/com/google/cloud/solutions/bqremoteencryptionfn/BqTransformFnApp.java

## Setup and usage

No setup information established.

## Limitations and caveats

- Limitations: * The de-identification and re-identification processing occurs through a Cloud Run service.
- Limitations: Please provision the Cloud Run CPU/Memory in accordance with your compute requirements
- Limitations: * When using DLP consider following:
- Limitations: * Use at least --cpu=4 --memory=8Gi for Cloud Run instance
- Limitations: * When using DLP consider following limits for throughput and cost considerations:
- Limitations: * Limit to 10000 or fewer items for DLP processing
- Limitations: * Ensure BigQuery, Cloud Run service and DLP templates are in the same cloud region

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/bigquery-dlp-remote-function/blob/main/README.md
- README SHA: 7724db65013fcb797389cce2d0044be325f0f1ec
- Manifests: build.gradle
- Sampled source files: src/main/java/com/google/cloud/solutions/bqremoteencryptionfn/BigQueryFnCallController.java, src/main/java/com/google/cloud/solutions/bqremoteencryptionfn/BigQueryRemoteFnRequest.java, src/main/java/com/google/cloud/solutions/bqremoteencryptionfn/BigQueryRemoteFnResponse.java, src/main/java/com/google/cloud/solutions/bqremoteencryptionfn/BqTransformFnApp.java
- Git tree state: captured
- Evidence fingerprint: 8e272f062136b641038b8044df5b13dc3678aa6dac1d63cb974794188eb10609

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
