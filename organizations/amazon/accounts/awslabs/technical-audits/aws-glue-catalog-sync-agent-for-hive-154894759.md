# awslabs/aws-glue-catalog-sync-agent-for-hive

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-glue-catalog-sync-agent-for-hive
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:23:38+00:00

## Project purpose

The Hive Glue Catalog Sync Agent is a software module that can be installed and configured within a Hive Metastore server, and provides outbound synchronisation to the AWS Glue Data Catalog for tables stored on Amazon S3. This enables you to seamlessly create objects on the AWS Catalog as they are created within your existing Hadoop/Hive environment without any operational overhead or tasks.

## Why this project is used

Enables synchronizing metadata changes (Create/Drop table/partition) from Hive Metastore to AWS Glue Data Catalog

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: HiveGlueCatalogSyncAgent, aws-java-sdk-core, aws-java-sdk-logs, hive-common, hive-exec, hive-metastore, junit, log4j-over-slf4j, logback-classic, maven-assembly-plugin, maven-compiler-plugin, slf4j-api, stringtemplate
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/amazonaws/services/glue/catalog/CloudWatchLogsReporter.java, src/main/java/com/amazonaws/services/glue/catalog/HiveGlueCatalogSyncAgent.java, src/main/java/com/amazonaws/services/glue/catalog/HiveUtils.java, bin/deploy.sh

## Setup and usage

- Installation: You can build the software yourself by configuring Maven and issuing mvn package, which will result in the binary being built to aws-glue-catalog-sync-agent/target/HiveGlueCatalogSyncAgent-1.3.2-SNAPSHOT.jar, or alternatively you can download the jar from s3://awslabs-code-us-east-1/HiveGlueCatalogSyncAgent/HiveGlueCatalogSyncAgent-1.3.2-SNAPSHOT.j

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-glue-catalog-sync-agent-for-hive/blob/master/README.md
- README SHA: 94c85de77c234e35381c9d0ab7436449e32d38f2
- Manifests: pom.xml
- Sampled source files: src/main/java/com/amazonaws/services/glue/catalog/CloudWatchLogsReporter.java, src/main/java/com/amazonaws/services/glue/catalog/HiveGlueCatalogSyncAgent.java, src/main/java/com/amazonaws/services/glue/catalog/HiveUtils.java, bin/deploy.sh
- Git tree state: captured
- Evidence fingerprint: a960e2ea974a5b2b2c9e1c573a6fffe8cf367a66fef481fa0ebf1d39e7ef1a1b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
