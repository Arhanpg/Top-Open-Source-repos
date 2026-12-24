# GoogleCloudPlatform/cloud-spanner-r2dbc

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloud-spanner-r2dbc
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:09:22+00:00

## Project purpose

This project contains:

## Why this project is used

R2DBC driver for Google Cloud Spanner

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: assertj-core, checkstyle, cloud-spanner-r2dbc, cloud-spanner-r2dbc-parent, cloud-spanner-r2dbc-sample, cloud-spanner-r2dbc-samples, commons-io, commons-lang3, exec-maven-plugin, gax-grpc, google-cloud-spanner, jacoco-maven-plugin, junit-bom, junit-jupiter-api, junit-jupiter-engine, junit-jupiter-params, libraries-bom, maven-checkstyle-plugin, maven-deploy-plugin, maven-failsafe-plugin, maven-gpg-plugin, maven-jar-plugin, maven-javadoc-plugin, maven-source-plugin, maven-surefire-plugin, mockito-core, native-maven-plugin, nexus-staging-maven-plugin, r2dbc-spi, r2dbc-spi-test, reactive-streams-tck, reactor-bom, reactor-core, reactor-extra, reactor-test, slf4j-api, slf4j-simple, surefire-junit-platform, surefire-testng, testng
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cloud-spanner-r2dbc-samples/cloud-spanner-r2dbc-sample/src/main/java/com/example/BookExampleApp.java, cloud-spanner-r2dbc-samples/cloud-spanner-r2dbc-sample/src/main/java/com/example/SampleApplication.java, cloud-spanner-r2dbc/src/main/java/com/google/cloud/spanner/r2dbc/api/SpannerConnection.java, cloud-spanner-r2dbc/src/main/java/com/google/cloud/spanner/r2dbc/BindingFailureException.java

## Setup and usage

- Usage: After setting up the dependency and authentication, you can begin directly using the driver.
- Usage: The rest of this documentation will show examples of directly using the driver.
- Usage: In a real application, you should use one of R2DBC's user-friendly client APIs instead.
- Usage: To start using Cloud Spanner R2DBC driver, configure the R2DBC connection factory either programmatically, as shown below, or with a URL.
- Usage: import static com.google.cloud.spanner.r2dbc.SpannerConnectionFactoryProvider.PROJECT;
- Usage: import static com.google.cloud.spanner.r2dbc.SpannerConnectionFactoryProvider.INSTANCE;
- Usage: ConnectionFactory connectionFactory =
- Usage: ConnectionFactories.get(ConnectionFactoryOptions.builder()

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloud-spanner-r2dbc/blob/main/README.md
- README SHA: fea7ef1480d94ab0c3a145d7a52e42f855e35964
- Manifests: pom.xml, cloud-spanner-r2dbc-samples/pom.xml, cloud-spanner-r2dbc/pom.xml, cloud-spanner-r2dbc-samples/cloud-spanner-r2dbc-sample/pom.xml
- Sampled source files: cloud-spanner-r2dbc-samples/cloud-spanner-r2dbc-sample/src/main/java/com/example/BookExampleApp.java, cloud-spanner-r2dbc-samples/cloud-spanner-r2dbc-sample/src/main/java/com/example/SampleApplication.java, cloud-spanner-r2dbc/src/main/java/com/google/cloud/spanner/r2dbc/api/SpannerConnection.java, cloud-spanner-r2dbc/src/main/java/com/google/cloud/spanner/r2dbc/BindingFailureException.java
- Git tree state: captured
- Evidence fingerprint: d824b6ce9faf9a81c04c126464b4988e870b3b88fb05d1d22f561a1891fb2170

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
