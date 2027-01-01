# aws/opensearch-java-aws

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/opensearch-java-aws
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:34:17+00:00

## Project purpose

This repository provides typed Java data-plane clients for:

## Why this project is used

This repository provides typed Java data-plane clients for:

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Mustache, Shell, Python, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle Kotlin build file, Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: samples/src/main/java/software/amazon/opensearch/client/samples/Main.java, java-client/src/main/java/software/amazon/opensearch/client/aos/_types/EmptyTransform.java, java-client/src/main/java/software/amazon/opensearch/client/aos/_types/FieldSort.java, java-client/src/main/java/software/amazon/opensearch/client/aos/_types/FieldSortNumericType.java

## Setup and usage

- Quick start: AOS: The endpoint may be a full HTTPS URL or a bare host. The client signs requests
- Quick start: AOS: with the AOS SigV4 service name es.
- Quick start: AOS: import java.util.Map;
- Quick start: AOS: import software.amazon.awssdk.http.SdkHttpClient;
- Quick start: AOS: import software.amazon.awssdk.http.urlconnection.UrlConnectionHttpClient;
- Quick start: AOS: import software.amazon.opensearch.client.aos.OpenSearchClient;
- Quick start: AOS: import software.amazon.opensearch.client.aos.core.SearchResponse;
- Quick start: AOS: import software.amazon.awssdk.regions.Region;

## Limitations and caveats

- Current limitations: - The specialized Bulk, Index, Create, Update, Mget, and Msearch
- Current limitations: APIs are available in both packages. Termvectors is available only in AOS
- Current limitations: because it is excluded from the AOSS API surface.
- Current limitations: - The final Maven coordinate, publication metadata, and release process remain
- Current limitations: - AOS and AOSS models are separate types even when their API shapes match.
- Security: See AWS Security for information about
- Security: reporting security issues. Do not disclose credentials in issues, examples,
- Security: logs, or test fixtures.

## Evidence and provenance

- README: https://github.com/aws/opensearch-java-aws/blob/main/README.md
- README SHA: 076db376a91b0d9ff3601bdff803e124be5f674a
- Manifests: build.gradle.kts, .ci/Dockerfile, buildSrc/build.gradle.kts, java-client/build.gradle.kts, java-codegen/build.gradle.kts, samples/build.gradle.kts
- Sampled source files: samples/src/main/java/software/amazon/opensearch/client/samples/Main.java, java-client/src/main/java/software/amazon/opensearch/client/aos/_types/EmptyTransform.java, java-client/src/main/java/software/amazon/opensearch/client/aos/_types/FieldSort.java, java-client/src/main/java/software/amazon/opensearch/client/aos/_types/FieldSortNumericType.java
- Git tree state: captured
- Evidence fingerprint: 9024da9f2d89b207f657d5d5904552fb19b96cf95e627584101b8a6861361c2b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
