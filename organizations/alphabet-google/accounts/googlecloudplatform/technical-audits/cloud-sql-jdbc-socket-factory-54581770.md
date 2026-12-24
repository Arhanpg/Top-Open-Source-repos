# GoogleCloudPlatform/cloud-sql-jdbc-socket-factory

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloud-sql-jdbc-socket-factory
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:18:02+00:00

## Project purpose

[ci-badge]: https://github.com/GoogleCloudPlatform/cloud-sql-jdbc-socket-factory/actions/workflows/tests.yml/badge.svg?event=push [ci-build]: https://github.com/GoogleCloudPlatform/cloud-sql-jdbc-socket-factory/actions/workflows/tests.yml?query=event%3Apush+branch%3Amain

## Why this project is used

A collection of Java libraries for connecting securely to Cloud SQL

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell, Python, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: HikariCP, api-common, asm, asm-analysis, asm-tree, asm-util, attrs, auto-value-annotations, bcpkix-jdk18on, bcprov-jdk18on, certifi, cffi, charset-normalizer, checker-compat-qual, checker-qual, click, clirr-maven-plugin, colorlog, commons-codec, conscrypt-openjdk-uber, cryptography, dnsjava, error_prone_annotations, error_prone_core, fmt-maven-plugin, gax, gax-grpc, gcp-docuploader, gcp-releasetool, google-api-client, google-api-core, google-api-services-sqladmin, google-auth, google-auth-library-credentials, google-auth-library-oauth2-http, google-cloud-core, google-cloud-shared-config, google-cloud-sql, google-cloud-storage, google-crc32c, google-http-client, google-http-client-gson, google-http-client-jackson2, google-java-format, google-oauth-client, google-resumable-media, googleapis-common-protos, grpc-api, grpc-context, grpc-google-cloud-sql-v1beta4, grpc-inprocess, grpc-stub, grpc-testing, gson, guava, httpclient, httpcore, idna, j2objc-annotations, jacoco-maven-plugin, jaraco-classes, jaraco-context, jaraco-functools, jdbc-socket-factory-core, jdbc-socket-factory-parent, jeepney, jinja2, jmock, jnr-enxio, jnr-unixsocket, jspecify, jsr305, junit, junit-bom, junit-platform-commons, junit-platform-engine, junit-platform-native, junit-vintage-engine, keyring, logback-classic, mariadb-java-client, mariadb-socket-factory, markupsafe, maven-assembly-plugin, maven-checkstyle-plugin, maven-compiler-plugin, maven-dependency-plugin, maven-enforcer-plugin, maven-gpg-plugin, maven-jar-plugin, maven-javadoc-plugin, maven-release-plugin, maven-source-plugin, maven-surefire-plugin, mssql-jdbc, mysql-connector-j, mysql-socket-factory-connector-j-8, native-maven-plugin, nativeimage, netty-bom, opencensus-api, os-maven-plugin, proto-google-cloud-sql-v1beta4, proto-google-common-protos, protobuf-java, protoc-jar-maven-plugin, r2dbc-pool, r2dbc-spi, reactive-streams, reactor-core, reactor-netty, schemas, slf4j-api, threetenbp, truth, versions-maven-plugin
- Build/package tools: Maven project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: core/src/main/java/com/google/cloud/sql/AuthType.java, core/src/main/java/com/google/cloud/sql/ConnectorConfig.java, core/src/main/java/com/google/cloud/sql/ConnectorRegistry.java, core/src/main/java/com/google/cloud/sql/core/AccessTokenSupplier.java

## Setup and usage

- Usage: For usage information specific to your database engine and driver, see the pages below:
- Usage: * Connecting to Cloud SQL using JDBC
- Usage: * Connecting to Cloud SQL using R2DBC
- Usage: Post-quantum key exchange (X25519MLKEM768) is automatic for JDBC on runtimes
- Usage: whose default TLS 1.3 provider supports it (such as JDK 27+ and JDK 25.0.5+),
- Usage: and otherwise enabled with a single opt-in connection property
- Usage: (cloudSqlTlsProvider=AUTO / TLS_PROVIDER=AUTO); see the
- Usage: Post-Quantum Cryptography Guide.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloud-sql-jdbc-socket-factory/blob/main/README.md
- README SHA: 75e351272ae00fbd58fad165293cd56dd36f8cd9
- Manifests: pom.xml, .kokoro/requirements.txt, core/pom.xml, schemas/pom.xml, jdbc/mariadb/pom.xml, jdbc/mysql-j-8/pom.xml
- Sampled source files: core/src/main/java/com/google/cloud/sql/AuthType.java, core/src/main/java/com/google/cloud/sql/ConnectorConfig.java, core/src/main/java/com/google/cloud/sql/ConnectorRegistry.java, core/src/main/java/com/google/cloud/sql/core/AccessTokenSupplier.java
- Git tree state: captured
- Evidence fingerprint: d25c50f78a05630db4cb46b24d1ae3df363c0220866e1ffd3c2ee5b27eb56c3b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
