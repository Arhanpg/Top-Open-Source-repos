# GoogleCloudPlatform/bq-pii-classifier

- Company: Alphabet (Google)
- GitHub account: [https://github.com/GoogleCloudPlatform](https://github.com/GoogleCloudPlatform)
- Mapping status: official-project-linked
- Repository: [GoogleCloudPlatform/bq-pii-classifier](https://github.com/GoogleCloudPlatform/bq-pii-classifier)
- Default branch: main
- README: [Open upstream README](https://github.com/GoogleCloudPlatform/bq-pii-classifier/blob/main/README.md)
- README blob SHA: c5876d3662aa7c9c19fcd2a4f5170e37a90ca2b1
- README bytes captured: 6694
- README truncated at capture limit: False
- Repository ID: 460838100
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Automatically discover and tag PII data across BigQuery tables and apply column-level access controls based on confidentiality level.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-14T08:16:31+00:00

### Short excerpt (up to 300 words)

> BigQuery PII Classifier is

### README headings

- BigQuery PII Classifier
- Updates
- Overview
- Solution Modes
- Standard Mode
- Discovery Service Mode
- Which mode to use?
- Cost Control
- Data Access Model Example

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> BigQuery PII Classifier is

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 211,822 |
| HCL | 131,006 |
| Shell | 101,683 |
| Smarty | 28,497 |
| Python | 25,210 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- services/pom.xml (capture: captured) — dependency clues: bq-pii-classifier, jackson-bom, libraries-bom, spring-boot-dependencies, spring-boot-starter-parent, spring-cloud-dependencies
- helpers/bq-list-locations/requirements.txt (capture: captured) — dependency clues: google-cloud-bigquery
- services/dispatcher-inspection-app/pom.xml (capture: captured) — dependency clues: bq-pii-classifier, bq-pii-classifier-dispatcher-app, bq-pii-classifier-library, gson, jib-maven-plugin, spring-boot-maven-plugin, spring-boot-starter-actuator, spring-boot-starter-test, spring-boot-starter-web
- services/dispatcher-tagging-app/pom.xml (capture: captured) — dependency clues: bq-pii-classifier, bq-pii-classifier-library, bq-pii-classifier-tagging-dispatcher-app, gson, jib-maven-plugin, spring-boot-maven-plugin, spring-boot-starter-actuator, spring-boot-starter-test, spring-boot-starter-web
- services/inspector-app/pom.xml (capture: captured) — dependency clues: bq-pii-classifier, bq-pii-classifier-inspector-app, bq-pii-classifier-library, jib-maven-plugin, spring-boot-maven-plugin, spring-boot-starter-actuator, spring-boot-starter-test, spring-boot-starter-web
- services/library/pom.xml (capture: captured) — dependency clues: bq-pii-classifier, bq-pii-classifier-library, commons-lang3, google-cloud-bigquery, google-cloud-dlp, google-cloud-pubsub, google-cloud-storage, junit, junit-vintage-engine, logback-classic, logstash-logback-encoder, mockito-core, protobuf-java, slf4j-api, spring-boot-starter, spring-boot-starter-test, spring-boot-starter-web

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 65
- Forks at capture: 19
- Last updated: 2026-10-02T11:54:27Z
- Last pushed: 2026-12-10T09:14:13Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/GoogleCloudPlatform/bq-pii-classifier)
- [README](https://github.com/GoogleCloudPlatform/bq-pii-classifier/blob/main/README.md)
- [Issues](https://github.com/GoogleCloudPlatform/bq-pii-classifier/issues)
- [Releases](https://github.com/GoogleCloudPlatform/bq-pii-classifier/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
