# aws-samples/iceberg-streaming-examples

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/iceberg-streaming-examples](https://github.com/aws-samples/iceberg-streaming-examples)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/iceberg-streaming-examples/blob/main/README.md)
- README blob SHA: 45012caeff7840bed2a9aea3a31313a8da23f20d
- README bytes captured: 42661
- README truncated at capture limit: False
- Repository ID: 819994974
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This repo contains examples of high throughput ingestion using Apache Spark and Apache Iceberg. These examples cover IoT and CDC scenarios using best practices. The code can be deployed into any Spark compatible engine like Amazon EMR Serverless or AWS Glue. A fully local developer environment is also provided.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T12:42:25+00:00

### Short excerpt (up to 300 words)

> Apache Kafka has become Java 17 or 21 The code here is

### README headings

- Streaming Apache Iceberg examples using Apache Spark
- Run configuration and unified arguments
- The knob matrix replaces a zoo of classes
- was SparkCustomIcebergIngestMoR:            merge-on-read parquet + scheduled compaction
- was SparkCustomIcebergIngestMoRS3BucketsAvro: Avro files + object-storage layout
- was the ORC variants:
- was SparkNativeIcebergIngestAvro:           Avro payload, native writer
- was SparkS3TablesMergeV2/V3:                v2 vs v3 A/B with everything else identical
- catch-up / backfill: drain the topic and stop
- Quick start: the IoT scenario locally (docker compose, v3 tables)
- 1. Kafka broker (KRaft, official apache/kafka image) on localhost:9092
- 2. Build the local uber-jar (dev profile bundles Spark + Iceberg 1.11)
- 3. Spark 4 on Java 17 needs the JVM module options (spark-submit injects these for you;
- running with plain `java` you must pass them - same list as the IDE section below)
- 4. Terminal A: produce EV telemetry (protobuf; unthrottled - use rate=/count= to bound it)
- 5. Terminal B: ingest into the Iceberg v3 table bigdata.vehicle_telemetry (./warehouse)
- Producing streaming data (three formats, two domains)
- Pattern and parity matrix
- IoT scenario: EV vehicle telemetry
- Deduplication strategies
- JSON dead-letter table
- Restrict the affected partitions in the `ON` clause
- Tune commit retries
- CDC scenario
- Notes on the MERGE pattern
- CDC correctness: deterministic ordering and stale-change guards
- Maintenance
- Compaction from inside the job (`compaction=inline|scheduled`)
- Rewrite manifests from time to time
- Expire old metadata files automatically

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Streaming Apache Iceberg examples using Apache Spark

> Apache Kafka has become

### Technology and requirements: Requirements

> Java 17 or 21

### Limitations and security: Security

> The code here is

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 175,173 |
| Python | 131,758 |
| Shell | 5,516 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pom.xml (capture: captured) — dependency clues: avro, avro-maven-plugin, dependency-check-maven, iceberg-aws-bundle, iceberg-spark-runtime-4.0_${scala.binary.version}, jackson-core, jakarta.xml.bind-api, jaxb-runtime, jaxws-rt, junit-jupiter, kafka-clients, log4j-slf4j-impl, maven-compiler-plugin, maven-enforcer-plugin, maven-help-plugin, maven-shade-plugin, maven-surefire-plugin, protobuf-java, protobuf-java-util, protoc-jar-maven-plugin
- python/pyproject.toml (capture: captured) — dependency clues: boto3, fastavro, kafka-python, protobuf, pyspark, zstandard

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 32
- Forks at capture: 8
- Last updated: 2026-11-16T07:43:29Z
- Last pushed: 2026-07-16T08:25:50Z
- Topics: apache-iceberg, apache-spark, structured-streaming

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/iceberg-streaming-examples)
- [README](https://github.com/aws-samples/iceberg-streaming-examples/blob/main/README.md)
- [Issues](https://github.com/aws-samples/iceberg-streaming-examples/issues)
- [Releases](https://github.com/aws-samples/iceberg-streaming-examples/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
