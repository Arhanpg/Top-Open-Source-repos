# GoogleCloudPlatform/alloydb-java-connector

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/alloydb-java-connector
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-04T12:51:06+00:00

## Project purpose

[ci-badge]: https://github.com/GoogleCloudPlatform/alloydb-java-connector/actions/workflows/ci.yaml/badge.svg?event=push [ci-build]: https://github.com/GoogleCloudPlatform/alloydb-java-connector/actions/workflows/ci.yaml?query=event%3Apush+branch%3Amain [maven-version-image]: https://img.shields.io/maven-central/v/com.google.cloud/alloydb-jdbc-connector.svg [maven-version-link]: https://central.sonatype.com/artifact/com.google.cloud/alloydb-jdbc-connector/

## Why this project is used

A Java library for connecting securely to your AlloyDB instances.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell, Python, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: -install-without-bom, -snapshot, -snippets, HikariCP, alloydb-connector-parent, alloydb-jdbc-connector, api-common, bcpkix-jdk18on, bcprov-jdk18on, build-helper-maven-plugin, clirr-maven-plugin, common, error_prone_annotations, error_prone_core, exporter-metrics, failureaccess, flatten-maven-plugin, gax, gax-grpc, google-auth-library-credentials, google-auth-library-oauth2-http, google-cloud--samples, google-cloud-alloydb, google-cloud-alloydb-bom, google-cloud-alloydb-connectors-bom, google-cloud-monitoring, google-cloud-shared-config, google-cloud-shared-dependencies, grpc-api, grpc-bom, grpc-google-cloud-alloydb-v1alpha, grpc-inprocess, grpc-protobuf, grpc-stub, grpc-testing, guava, jacoco-maven-plugin, jmock, junit, logback-classic, maven-compiler-plugin, maven-dependency-plugin, maven-deploy-plugin, nexus-staging-maven-plugin, opentelemetry-api, opentelemetry-sdk-common, opentelemetry-sdk-metrics, opentelemetry-semconv, postgresql, proto-google-cloud-alloydb-connectors-v1, proto-google-cloud-alloydb-v1alpha, proto-google-common-protos, protobuf-java, shared-configuration, shared-resourcemapping, slf4j-api, truth
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: alloydb-jdbc-connector/src/main/java/com/google/cloud/alloydb/AccessTokenSupplier.java, alloydb-jdbc-connector/src/main/java/com/google/cloud/alloydb/AlloyDBAdminClientFactory.java, alloydb-jdbc-connector/src/main/java/com/google/cloud/alloydb/AsyncRateLimiter.java, alloydb-jdbc-connector/src/main/java/com/google/cloud/alloydb/AuthType.java

## Setup and usage

- Usage: This library provides a [socket factory][socket-factory] for use with the
- Usage: [JDBC Postgres Driver][postgres-driver]. At a high level, you will need to:
- Usage: 1. Configure IAM permissions
- Usage: 1. Add the Connector and Postgres driver as dependencies
- Usage: 1. Configure a connection pool that configures the driver to use the Connector
- Usage: For information on configuring a connection, see the [documentation][jdbc-doc].
- Usage: If you're using Spring Boot, consider using the [Spring Boot AlloyDB starter][spring-boot].
- Usage: [socket-factory]: https://docs.oracle.com/javase/8/docs/api/javax/net/SocketFactory.html

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/alloydb-java-connector/blob/main/README.md
- README SHA: a3355ee48dfc3bbe7cb49769aab917a7d851e1cc
- Manifests: pom.xml, alloydb-jdbc-connector/pom.xml, samples/pom.xml, samples/install-without-bom/pom.xml, samples/snapshot/pom.xml, samples/snippets/pom.xml
- Sampled source files: alloydb-jdbc-connector/src/main/java/com/google/cloud/alloydb/AccessTokenSupplier.java, alloydb-jdbc-connector/src/main/java/com/google/cloud/alloydb/AlloyDBAdminClientFactory.java, alloydb-jdbc-connector/src/main/java/com/google/cloud/alloydb/AsyncRateLimiter.java, alloydb-jdbc-connector/src/main/java/com/google/cloud/alloydb/AuthType.java
- Git tree state: captured
- Evidence fingerprint: 218369e055a8ca063d188cd6be5fa238b48c0126d1860d8b7d0df70b3d61ba96

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
