# awslabs/aws-greengrass-labs-kvs-stream-uploader

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-greengrass-labs-kvs-stream-uploader
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T20:31:07+00:00

## Project purpose

This package builds an AWS Greengrass component that can be deployed to Greengrass core device and enable Amazon Kinesis Video Streams (KVS) service to ingest video workload from brownfield IP cameras. Kinesis Video Streams (KVS) is an AWS service that lets IP cameras stream video to AWS for storage, replay and analytics.

## Why this project is used

This package builds an AWS Greengrass component that can be deployed to Greengrass core device and enable Amazon Kinesis Video Streams (KVS) service to ingest video workload from brownfield IP cameras. Kinesis Video Streams (KVS) is an AWS service that lets IP cameras stream video to AWS for storage, replay and analytics.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: StreamUploader, amazon-kinesis-video-streams-parser-library, aws-java-sdk-bom, aws-java-sdk-core, bom, build-helper-maven-plugin, commons-lang3, gst1-java-core, jacoco-maven-plugin, jna, jna-platform, junit-jupiter-api, junit-jupiter-engine, log4j-api, log4j-core, lombok, maven-compiler-plugin, maven-failsafe-plugin, maven-pmd-plugin, maven-shade-plugin, maven-surefire-plugin, mockito-inline, mockito-junit-jupiter, spotbugs-maven-plugin, system-stubs-jupiter
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/integrationtests/java/com/aws/iot/integrationtests/edgeconnectorforkvs/HistoricalUploadingIntegrationTest.java, src/integrationtests/java/com/aws/iot/integrationtests/edgeconnectorforkvs/LiveUploadingIntegrationTest.java, src/integrationtests/java/com/aws/iot/integrationtests/edgeconnectorforkvs/videorecorder/VideoRecorderIntegrationTest.java, src/integrationtests/java/com/aws/iot/integrationtests/edgeconnectorforkvs/videorecorder/VideoRecorderNewRecorderAppPathTest.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-greengrass-labs-kvs-stream-uploader/blob/main/README.md
- README SHA: bc0f97ff2d97b79ab20b736067b773f08a22449e
- Manifests: pom.xml
- Sampled source files: src/integrationtests/java/com/aws/iot/integrationtests/edgeconnectorforkvs/HistoricalUploadingIntegrationTest.java, src/integrationtests/java/com/aws/iot/integrationtests/edgeconnectorforkvs/LiveUploadingIntegrationTest.java, src/integrationtests/java/com/aws/iot/integrationtests/edgeconnectorforkvs/videorecorder/VideoRecorderIntegrationTest.java, src/integrationtests/java/com/aws/iot/integrationtests/edgeconnectorforkvs/videorecorder/VideoRecorderNewRecorderAppPathTest.java
- Git tree state: captured
- Evidence fingerprint: 7cf7c3839ea121760c9583ea7e66a02a83234600993b25eccc33e7ff8b2ab092

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
