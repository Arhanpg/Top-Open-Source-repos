# aws-samples/sample-multi-source-cdc-iceberg-lakehouse

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-multi-source-cdc-iceberg-lakehouse](https://github.com/aws-samples/sample-multi-source-cdc-iceberg-lakehouse)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-multi-source-cdc-iceberg-lakehouse/blob/main/README.md)
- README blob SHA: 225bed64b23a8c8c8bcfe1fc72a2b2877b848103
- README bytes captured: 16756
- README truncated at capture limit: False
- Repository ID: 1340937198
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Multi-source CDC lakehouse on AWS: stream changes from Oracle, Aurora PostgreSQL, CockroachDB, and Kafka into Apache Iceberg via Amazon Data Firehose or Debezium with Managed Flink, and query from Athena and Snowflake

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:00:13+00:00

### Short excerpt (up to 300 words)

> The Iceberg Data Lakehouse **Multi-source data integration**: Ingests The architecture consists of AWS Account with appropriate For the sample's security

### README headings

- **Iceberg Data Lakehouse** : _A comprehensive data platform for multi-source ingestion, real-time processing, and analytics using Apache Iceberg on AWS_
- Important Notice
- Table of Contents
- About Iceberg Data Lakehouse
- Solution Vision
- Solution Architecture
- Key Features
- Getting Started
- Prerequisites
- Quick Deployment
- Data Generation
- Data Lake Structure
- Path 1 (Firehose) - Glue Catalog Databases (4 databases)
- Path 2 (Flink) - Glue Catalog Databases (4 databases)
- S3 Tables (8 namespaces, 16 tables)
- Tables per Database
- S3 Iceberg Data Lake
- Data Ingestion Patterns
- Query Access Points
- Destroy Resources
- Destroy everything (reverse dependency order)
- Or destroy the Terraform backend
- Detailed Documentation
- Architecture Diagrams
- Layer-Specific Documentation
- Implementation Guides
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: About Iceberg Data Lakehouse

> The Iceberg Data Lakehouse

### Features and capabilities: Key Features

> **Multi-source data integration**: Ingests

### Architecture and design: Solution Architecture

> The architecture consists of

### Technology and requirements: Prerequisites

> AWS Account with appropriate

### Limitations and security: Security

> For the sample's security

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 481,516 |
| Java | 210,793 |
| Shell | 116,262 |
| Makefile | 36,746 |
| Python | 7,951 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- flink/pom.xml (capture: captured) — dependency clues: *, aws-kinesisanalytics-runtime, aws-msk-iam-auth, commons-configuration, flink-clients, flink-connector-kafka, flink-iceberg-sink, flink-json, flink-streaming-java, flink-table-api-java-bridge, flink-table-planner-loader, hadoop-common, hadoop-shaded-guava, iceberg-aws-bundle, iceberg-flink-runtime-2.0, jackson-databind, logback-classic, maven-shade-plugin, slf4j-api, stax2-api
- iac/roots/datasources/data-generator/generator/pom.xml (capture: captured) — dependency clues: aws-java-sdk-secretsmanager, aws-msk-iam-auth, financial-transaction-generator, jackson-databind, kafka-clients, logback-classic, maven-assembly-plugin, maven-compiler-plugin, mssql-jdbc, mysql-connector-j, ojdbc11, postgresql, secretsmanager, slf4j-api

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-09-20T20:52:21Z
- Last pushed: 2026-10-06T00:00:59Z
- Topics: amazon-msk, apache-flink, apache-iceberg, athena, cdc, data-firehose, data-lakehouse, debezium, snowflake, terraform

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-multi-source-cdc-iceberg-lakehouse)
- [README](https://github.com/aws-samples/sample-multi-source-cdc-iceberg-lakehouse/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-multi-source-cdc-iceberg-lakehouse/issues)
- [Releases](https://github.com/aws-samples/sample-multi-source-cdc-iceberg-lakehouse/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
