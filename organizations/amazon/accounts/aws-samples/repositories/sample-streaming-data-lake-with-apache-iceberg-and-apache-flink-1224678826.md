# aws-samples/sample-streaming-data-lake-with-apache-iceberg-and-apache-flink

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-streaming-data-lake-with-apache-iceberg-and-apache-flink](https://github.com/aws-samples/sample-streaming-data-lake-with-apache-iceberg-and-apache-flink)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-streaming-data-lake-with-apache-iceberg-and-apache-flink/blob/main/README.md)
- README blob SHA: 67e8a86fdc87685a2008c9d15a70ca01c208e05b
- README bytes captured: 23025
- README truncated at capture limit: False
- Repository ID: 1224678826
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T07:38:35+00:00

### Short excerpt (up to 300 words)

> ┌─────────────────┐ ┌──────────────────┐ ┌─────────────────────┐ │ **Local development** Java 17+ V3 deletion vectors require

### README headings

- Streaming to Apache Iceberg with Apache Flink on AWS
- What this repository gives you
- The samples
- Architecture at a glance
- Repository layout
- Prerequisites
- Quick start — local
- 1. Build everything
- 2. Start local Postgres (only needed for the DataStream sample with maintenance)
- 3. Configure local properties
- 4. Run a job
- 5. Generate data
- JSON events (used by DataStream, SQL, Dynamic)
- Same generator, Avro output with GSR schema registration (used by Dynamic Avro)
- Deploy to AWS
- One-time CDK bootstrap
- Deploy a sample
- Querying the tables
- Delete files and format versions
- Reader compatibility
- AWS SDK alignment on Managed Flink
- Maintenance options
- Testing
- Compile everything
- Run unit and property-based tests (jqwik)
- Run a single module's tests
- Static analysis (SpotBugs + FindSecBugs). May be limited on very recent JDKs.
- Operations and troubleshooting
- Cost notes
- Contributing

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture at a glance

> ┌─────────────────┐ ┌──────────────────┐ ┌─────────────────────┐ │

### Technology and requirements: Prerequisites

> **Local development** Java 17+

### Limitations and security: Reader compatibility

> V3 deletion vectors require

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 395,245 |
| TypeScript | 39,842 |
| Python | 9,262 |
| Shell | 1,034 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pom.xml (capture: captured) — dependency clues: arns, avro, aws-kinesisanalytics-runtime, commons-logging, findsecbugs-plugin, flink-avro, flink-clients, flink-connector-aws-kinesis-streams, flink-connector-base, flink-json, flink-runtime-web, flink-s3-fs-hadoop, flink-sql-connector-aws-kinesis-streams, flink-sql-connector-kafka, flink-streaming-java, flink-table-api-java-bridge, flink-table-planner-loader, flink-table-planner_${scala.binary.version}, flink-table-runtime, glue
- cdk-infrastructure/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, source-map-support, ts-node, typescript
- data-generator/pom.xml (capture: captured) — dependency clues: avro, data-generator, iceberg-flink-managed-samples, jackson-databind, jackson-datatype-jsr310, jqwik, junit-jupiter, kinesis, maven-compiler-plugin, maven-shade-plugin, reload4j, schema-registry-serde, shared-common, slf4j-api, slf4j-reload4j
- datastream-sample/pom.xml (capture: captured) — dependency clues: aws-kinesisanalytics-runtime, datastream-sample, flink-clients, flink-connector-aws-kinesis-streams, flink-connector-base, flink-runtime-web, flink-s3-fs-hadoop, flink-streaming-java, flink-table-runtime, hadoop-mapreduce-client-core, iceberg-aws-bundle, iceberg-flink-managed-samples, iceberg-flink-runtime-${iceberg.flink.suffix}, jqwik, junit-jupiter-api, junit-jupiter-engine, maven-compiler-plugin, maven-shade-plugin, mysql-connector-j, postgresql
- dynamic-sink-avro-sample/pom.xml (capture: captured) — dependency clues: avro, aws-kinesisanalytics-runtime, dynamic-sink-avro-sample, flink-avro, flink-clients, flink-connector-aws-kinesis-streams, flink-connector-base, flink-runtime-web, flink-s3-fs-hadoop, flink-streaming-java, flink-table-runtime, iceberg-aws-bundle, iceberg-flink-managed-samples, iceberg-flink-runtime-${iceberg.flink.suffix}, junit-jupiter-api, junit-jupiter-engine, maven-compiler-plugin, maven-shade-plugin, reload4j, s3-tables-catalog-for-iceberg
- dynamic-sink-sample/pom.xml (capture: captured) — dependency clues: aws-kinesisanalytics-runtime, dynamic-sink-sample, flink-clients, flink-connector-aws-kinesis-streams, flink-connector-base, flink-runtime-web, flink-s3-fs-hadoop, flink-streaming-java, flink-table-runtime, iceberg-aws-bundle, iceberg-flink-managed-samples, iceberg-flink-runtime-${iceberg.flink.suffix}, jqwik, junit-jupiter-api, junit-jupiter-engine, maven-compiler-plugin, maven-shade-plugin, reload4j, s3-tables-catalog-for-iceberg, shared-common

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-10-07T01:09:29Z
- Last pushed: 2026-09-14T07:29:43Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-streaming-data-lake-with-apache-iceberg-and-apache-flink)
- [README](https://github.com/aws-samples/sample-streaming-data-lake-with-apache-iceberg-and-apache-flink/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-streaming-data-lake-with-apache-iceberg-and-apache-flink/issues)
- [Releases](https://github.com/aws-samples/sample-streaming-data-lake-with-apache-iceberg-and-apache-flink/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
