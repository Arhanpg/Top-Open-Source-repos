# aws-samples/sample-keyspaces-cdc-streams-connectors

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-keyspaces-cdc-streams-connectors](https://github.com/aws-samples/sample-keyspaces-cdc-streams-connectors)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-keyspaces-cdc-streams-connectors/blob/main/README.md)
- README blob SHA: 3181616eb275a189ffc2f92ebf760f9004f85ad3
- README bytes captured: 13060
- README truncated at capture limit: False
- Repository ID: 1037880068
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Stream Amazon Keyspaces Change Data Capture (CDC) events to Amazon S3 using the AWS Keyspaces Streams Kinesis Adapter.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:11:16+00:00

### Short excerpt (up to 300 words)

> export STREAM_KEYSPACE_NAME="my-keyspace" export STREAM_TABLE_NAME="my-table" Security best practices for

### README headings

- Keyspaces CDC Streams Connectors
- Currently Available Connectors
- S3 Bucket Connector (`s3-bucket-connector`)
- S3 Vector Connector (`s3-vector-connector`)
- Amazon Keyspaces Materialized View connector (`keyspaces-materialized-view`)
- SQS Connector ('sqs-connector')
- Architecture
- Depoyment
- Configuration
- streams-application.conf
- Configuration Sections
- Stream Configuration
- Connector Configuration
- S3 Bucket Connector Configuration
- S3 Vector Connector Configuration
- Coordinator Configuration
- Lease Management Configuration
- Processor Configuration
- Environment Variables
- Environment Variable Examples
- Example Environment Variable Usage
- Docker/ECS Environment Variables
- Quick Start
- 1. Create a keyspace and a table with streams enabled
- 2. Deploy Infrastructure
- 3. Test with Sample Data
- 4. Verify S3 Output
- References
- Service Best Practices
- Security Best Practices

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Example Environment Variable Usage

> export STREAM_KEYSPACE_NAME="my-keyspace" export STREAM_TABLE_NAME="my-table"

### Limitations and security: Security Best Practices

> Security best practices for

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 296,241 |
| Shell | 18,782 |
| Python | 13,948 |
| Dockerfile | 3,816 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pom.xml (capture: captured) — dependency clues: bom, exec-maven-plugin, kcl-keyspaces-parent, maven-compiler-plugin, maven-surefire-plugin
- infrastructure-deploy/Dockerfile (capture: captured)
- kcl-keyspaces-app/pom.xml (capture: captured) — dependency clues: exec-maven-plugin, junit-jupiter, kcl-keyspaces-app, kcl-keyspaces-core, kcl-keyspaces-parent, keyspaces-materialized-view-connector, logback-classic, maven-compiler-plugin, maven-shade-plugin, maven-surefire-plugin, mockito-core, s3-bucket-connector, s3-vector-connector, slf4j-api, sqs-connector
- kcl-keyspaces-core/pom.xml (capture: captured) — dependency clues: amazon-kinesis-client, avro, aws-core, aws-sigv4-auth-cassandra-java-driver-plugin, bedrockruntime, cloudwatch, commons-jexl3, dynamodb, exec-maven-plugin, jackson-core, jackson-databind, jackson-datatype-jsr310, junit-jupiter, kcl-keyspaces-core, kcl-keyspaces-parent, keyspaces, keyspaces-streams-kinesis-adapter, kinesis, logback-classic, maven-compiler-plugin
- keyspaces-materialized-view-connector/pom.xml (capture: captured) — dependency clues: aws-sigv4-auth-cassandra-java-driver-plugin, java-driver-core, junit-jupiter, kcl-keyspaces-core, kcl-keyspaces-parent, keyspaces-materialized-view-connector, logback-classic, maven-compiler-plugin, maven-shade-plugin, maven-surefire-plugin, mockito-core, slf4j-api
- s3-bucket-connector/pom.xml (capture: captured) — dependency clues: junit-jupiter, kcl-keyspaces-core, kcl-keyspaces-parent, logback-classic, maven-compiler-plugin, maven-shade-plugin, maven-surefire-plugin, mockito-core, s3, s3-bucket-connector, slf4j-api

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 2
- Last updated: 2026-02-24T23:46:29Z
- Last pushed: 2026-03-02T03:24:42Z
- Topics: kcl, keyspaces, keyspaces-cdc-kcl-s3, keyspaces-cdc-streams, s3

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-keyspaces-cdc-streams-connectors)
- [README](https://github.com/aws-samples/sample-keyspaces-cdc-streams-connectors/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-keyspaces-cdc-streams-connectors/issues)
- [Releases](https://github.com/aws-samples/sample-keyspaces-cdc-streams-connectors/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
