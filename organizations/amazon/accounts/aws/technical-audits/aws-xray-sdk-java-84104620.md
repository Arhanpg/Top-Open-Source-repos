# aws/aws-xray-sdk-java

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-xray-sdk-java
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:13:40+00:00

## Project purpose

[The AWS X-Ray SDKs will enter maintenance mode on **February 25, 2026**][xray-sdk-daemon-timeline]. During maintenance mode, the X-Ray SDKs and Daemon will only receive critical bug fixes and security updates, and will not be updated to support new features.

## Why this project is used

The official AWS X-Ray Recorder SDK for Java.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: aws-xray-recorder-sdk-apache-http/src/main/java/com/amazonaws/xray/proxies/apache/http/DefaultHttpClient.java, aws-xray-recorder-sdk-apache-http/src/main/java/com/amazonaws/xray/proxies/apache/http/HttpClientBuilder.java, aws-xray-recorder-sdk-apache-http/src/main/java/com/amazonaws/xray/proxies/apache/http/TracedHttpClient.java, aws-xray-recorder-sdk-apache-http/src/main/java/com/amazonaws/xray/proxies/apache/http/TracedResponseHandler.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-xray-sdk-java/blob/master/README.md
- README SHA: 6192b9036becd83054cfbc9a46ca9ebf606abc33
- Manifests: build.gradle.kts, aws-xray-recorder-sdk-apache-http/build.gradle.kts, aws-xray-recorder-sdk-aws-sdk-core/build.gradle.kts, aws-xray-recorder-sdk-aws-sdk-instrumentor/build.gradle.kts, aws-xray-recorder-sdk-aws-sdk-v2-instrumentor/build.gradle.kts, aws-xray-recorder-sdk-aws-sdk-v2/build.gradle.kts
- Sampled source files: aws-xray-recorder-sdk-apache-http/src/main/java/com/amazonaws/xray/proxies/apache/http/DefaultHttpClient.java, aws-xray-recorder-sdk-apache-http/src/main/java/com/amazonaws/xray/proxies/apache/http/HttpClientBuilder.java, aws-xray-recorder-sdk-apache-http/src/main/java/com/amazonaws/xray/proxies/apache/http/TracedHttpClient.java, aws-xray-recorder-sdk-apache-http/src/main/java/com/amazonaws/xray/proxies/apache/http/TracedResponseHandler.java
- Git tree state: captured
- Evidence fingerprint: fd53aa310f81368b1f7616560fd426fbadc970edf854ace20d81edf5b332be34

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
