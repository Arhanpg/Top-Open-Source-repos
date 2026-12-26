# awslabs/aws-mysql-jdbc

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-mysql-jdbc
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:37:32+00:00

## Project purpose

**The Amazon Web Services (AWS) JDBC Driver for MySQL** allows an application to take advantage of the features of clustered MySQL databases. It is based on and can be used as a drop-in compatible for the MySQL Connector/J driver, and is compatible with all MySQL deployments.

## Why this project is used

The Amazon Web Services (AWS) JDBC Driver for MySQL is a driver that enables applications to take full advantage of the features of clustered MySQL databases.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Makefile, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @MYSQL_CJ_EXTENDED_PROD_NAME@, oci-java-sdk-common, protobuf-java
- Build/package tools: Gradle Kotlin build file, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/demo/java/customplugins/ExecutionTimeConnectionPlugin.java, src/demo/java/customplugins/ExecutionTimeConnectionPluginFactory.java, src/demo/java/customplugins/MethodCountConnectionPlugin.java, src/demo/java/customplugins/MethodCountConnectionPluginFactory.java

## Setup and usage

No setup information established.

## Limitations and caveats

- Known Limitations: Please note that as mentioned in the maintenance policy, there will not be any new feature work for the AWS JDBC Driver for MySQL. All new feature development will be targeted towards the AWS JDBC Driver, which can be used in place of the AWS JDBC Driver for MySQL. A migration guide containing instructions on how to transition from the AWS JDBC Dri

## Evidence and provenance

- README: https://github.com/awslabs/aws-mysql-jdbc/blob/main/README.md
- README SHA: cbb33e9ff709959407c6495067fcf4b3ceda99a9
- Manifests: build.gradle.kts, src/build/misc/pom.xml
- Sampled source files: src/demo/java/customplugins/ExecutionTimeConnectionPlugin.java, src/demo/java/customplugins/ExecutionTimeConnectionPluginFactory.java, src/demo/java/customplugins/MethodCountConnectionPlugin.java, src/demo/java/customplugins/MethodCountConnectionPluginFactory.java
- Git tree state: captured
- Evidence fingerprint: be4973c0b6644673848a41024fa3470c955bacf87e9fbacb04e4845c21e2a7e5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
