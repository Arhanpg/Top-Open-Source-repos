# aws-samples/flink-prometheus-iot-demo

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/flink-prometheus-iot-demo](https://github.com/aws-samples/flink-prometheus-iot-demo)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/flink-prometheus-iot-demo/blob/main/README.md)
- README blob SHA: a3585bf480ceb55bc261d72f2939a05e03788ac5
- README bytes captured: 12729
- README truncated at capture limit: False
- Repository ID: 885731989
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T11:00:25+00:00

### Short excerpt (up to 300 words)

> The demo includes the

### README headings

- Apache Flink Prometheus Connector demo - Vehicle IoT
- End-to-end architecture
- Vehicle telemetry data and pre-processing
- Raw vehicle events
- Pre-processing
- Aggregate metrics
- Running the demo on AWS
- Set up using CDK
- (Alternative) Manual set up
- Set up Grafana
- Run the demo locally, in IntelliJ
- Flink applications runtime configuration
- Configuring Vehicle event generator
- Configuring Pre-processor
- Configuring Raw event writer
- Prometheus quotas and throttling

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: End-to-end architecture

> The demo includes the

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 91,428 |
| TypeScript | 22,788 |
| Python | 3,939 |
| JavaScript | 585 |
| Shell | 552 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pom.xml (capture: captured) — dependency clues: aws-kinesisanalytics-runtime, bom, flink-clients, flink-connector-aws-kinesis-streams, flink-connector-base, flink-connector-kafka, flink-connector-kinesis, flink-connector-prometheus, flink-connector-prometheus-request-signer-amp, flink-json, flink-metrics-dropwizard, flink-prometheus-iot-demo, flink-runtime-web, flink-streaming-java, flink-test-utils, junit-jupiter, junit-jupiter-params, log4j-api, log4j-core, log4j-slf4j-impl
- cdk/package.json (capture: captured) — dependency clues: @aws-cdk/aws-lambda-python-alpha, @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- pre-processor/pom.xml (capture: captured) — dependency clues: aws-kinesisanalytics-runtime, flink-clients, flink-connector-base, flink-connector-kafka, flink-connector-prometheus, flink-connector-prometheus-request-signer-amp, flink-json, flink-metrics-dropwizard, flink-prometheus-iot-demo, flink-runtime-web, flink-streaming-java, flink-test-utils, junit-jupiter, junit-jupiter-params, log4j-api, log4j-core, log4j-slf4j-impl, lombok, maven-shade-plugin, pre-processor
- raw-event-writer/pom.xml (capture: captured) — dependency clues: aws-kinesisanalytics-runtime, flink-clients, flink-connector-base, flink-connector-kafka, flink-connector-prometheus, flink-connector-prometheus-request-signer-amp, flink-json, flink-prometheus-iot-demo, flink-runtime-web, flink-streaming-java, flink-test-utils, junit-jupiter, junit-jupiter-params, log4j-api, log4j-core, log4j-slf4j-impl, lombok, maven-shade-plugin, raw-event-writer
- vehicle-event-generator/pom.xml (capture: captured) — dependency clues: aws-kinesisanalytics-runtime, flink-clients, flink-connector-base, flink-connector-kafka, flink-json, flink-metrics-dropwizard, flink-prometheus-iot-demo, flink-runtime-web, flink-streaming-java, flink-test-utils, junit-jupiter, log4j-api, log4j-core, log4j-slf4j-impl, lombok, maven-shade-plugin, vehicle-event-generator
- cdk/lambda-python-layer/requirements.txt (capture: captured) — dependency clues: boto3, kafka-python

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 17
- Forks at capture: 4
- Last updated: 2026-06-25T07:06:03Z
- Last pushed: 2025-04-01T02:01:03Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/flink-prometheus-iot-demo)
- [README](https://github.com/aws-samples/flink-prometheus-iot-demo/blob/main/README.md)
- [Issues](https://github.com/aws-samples/flink-prometheus-iot-demo/issues)
- [Releases](https://github.com/aws-samples/flink-prometheus-iot-demo/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
