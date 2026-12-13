# awslabs/amazon-qldb-ledger-load-java

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-qldb-ledger-load-java
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-13T08:56:18+00:00

## Project purpose

This is a framework for asynchronous loading of data into an Amazon QLDB ledger. The framework receives events from a delivery channel and writes them to the target ledger, performing idempotency checks and ensuring that document revisions are written in order. The supported delivery channels are listed below.

## Why this project is used

An extensible framework for asynchronous, parallelized data-loading into a QLDB ledger.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: amazon-kinesis-client, amazon-qldb-driver-java, amazon-qldb-ledger-load, aws-lambda-java-core, aws-lambda-java-events, aws-lambda-java-log4j2, ion-java, junit-jupiter, log4j-api, log4j-core, log4j-slf4j-impl, maven-gpg-plugin, maven-javadoc-plugin, maven-jxr-plugin, maven-shade-plugin, maven-shade-plugin.log4j2-cachefile-transformer, maven-site-plugin, maven-source-plugin, maven-surefire-plugin, maven-surefire-report-plugin, nexus-staging-maven-plugin, qldb, sns, sqs
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/software/amazon/qldb/load/eventmap/LoadEventMapper.java, src/main/java/software/amazon/qldb/load/eventmap/LoadEventMapperBuilder.java, src/main/java/software/amazon/qldb/load/eventmap/LoadEventMapperFactory.java, src/main/java/software/amazon/qldb/load/eventmap/MappingFileLoadEventMapper.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-qldb-ledger-load-java/blob/main/README.md
- README SHA: ec1cf8c0b9dc8ef6ca8ce2a07a33ca945f060007
- Manifests: pom.xml
- Sampled source files: src/main/java/software/amazon/qldb/load/eventmap/LoadEventMapper.java, src/main/java/software/amazon/qldb/load/eventmap/LoadEventMapperBuilder.java, src/main/java/software/amazon/qldb/load/eventmap/LoadEventMapperFactory.java, src/main/java/software/amazon/qldb/load/eventmap/MappingFileLoadEventMapper.java
- Git tree state: captured
- Evidence fingerprint: 5599b982d3121726de5a968bd95e353029222e57a3c608cc1419f8701811034a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
