# aws/amazon-neptune-jdbc-driver

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-neptune-jdbc-driver
- Default branch: develop
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T02:03:59+00:00

## Project purpose

This driver provides read-only JDBC connectivity for the Amazon Neptune service using SQL, Gremlin, openCypher and SPARQL queries.

## Why this project is used

Amazon Neptune JDBC Driver by Amazon Web Services

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Python, Groovy, Shell, JavaScript, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle build file, Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/software/aws/neptune/common/EmptyResultSet.java, src/main/java/software/aws/neptune/common/EmptyResultSetMetadata.java, src/main/java/software/aws/neptune/common/gremlindatamodel/MetadataCache.java, src/main/java/software/aws/neptune/common/gremlindatamodel/resultset/GenericResultSet.java

## Setup and usage

No setup information established.

## Limitations and caveats

- Compatibility with AWS Neptune: | Engine Release | Driver Version |
- Compatibility with AWS Neptune: |----------------------------|----------------|
- Compatibility with AWS Neptune: | < 1.1.1.0 | 1.1.0 |
- Compatibility with AWS Neptune: | &ge; 1.1.1.0 and < 1.2.0.0 | 2.0.0+ |
- Compatibility with AWS Neptune: | &ge; 1.2.0.0 and < 1.2.1.0 | 3.0.0+ |
- Compatibility with AWS Neptune: | &ge; 1.2.1.0 | 3.0.2+ |
- Security Issue Notifications: If you discover a potential security issue in this project we ask that you notify AWS/Amazon Security via our vulnerability reporting page. Please do **not** create a public GitHub issue.

## Evidence and provenance

- README: https://github.com/aws/amazon-neptune-jdbc-driver/blob/develop/README.md
- README SHA: 9522675375da77936144cf42a4345642bf95a98c
- Manifests: build.gradle, tableau-connector/Dockerfile
- Sampled source files: src/main/java/software/aws/neptune/common/EmptyResultSet.java, src/main/java/software/aws/neptune/common/EmptyResultSetMetadata.java, src/main/java/software/aws/neptune/common/gremlindatamodel/MetadataCache.java, src/main/java/software/aws/neptune/common/gremlindatamodel/resultset/GenericResultSet.java
- Git tree state: captured
- Evidence fingerprint: f0b6411cc55020eee4b582bfd633a1fb5416e556ab653fe4b2b8b7d7e8eb10fe

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
