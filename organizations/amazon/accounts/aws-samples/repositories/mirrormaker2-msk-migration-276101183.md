# aws-samples/mirrormaker2-msk-migration

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/mirrormaker2-msk-migration](https://github.com/aws-samples/mirrormaker2-msk-migration)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/mirrormaker2-msk-migration/blob/master/README.md)
- README blob SHA: 17b4b22bd4c1e5683b11b2ded985b3f23220d61d
- README bytes captured: 29224
- README truncated at capture limit: False
- Repository ID: 276101183
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T22:19:11+00:00

### Short excerpt (up to 300 words)

> For more background on

### README headings

- MSK Migration Resources
- Overview
- Containerization for Kafka Connect
- Kafka Connect Image
- Prometheus Image
- Deployment
- Infrastructure
- Option 1: Automated Infrastructure Build
- Option 2: Manual Infrastructure Build
- Application and Monitoring
- Grafana/Prometheus
- Kafka Connect MirrorMaker Tasks
- FAQ
- When should I use this code sample to run MirrorMaker2?
- What does it cost to run this solution?
- Why do I need both `target.cluster.compression.type` and `producer.override.compression.type` (but not for `source` and `consumer`)?
- How do I adjust the configurations to run Kafka Connect against the source cluster, or a third cluster, instead of against the target cluster?
- How do I increase message max size limits?
- How can I fine-tune the replication settings?
- MSC
- CPC
- How can I minimize the number of duplicate messages I process in my consumers?
- My replication latency is high, what do I do?
- How does scaling work in Kafka  Connect? How should I size the ECS tasks and `tasks.max` setting?
- What metrics should I monitor to understand the health of Kafka Connect / MirrorMaker2?
- 1. **`kafka_connect_mirror_source_connector_replication_latency_ms_avg`**:
- 2. **`kafka_consumer_fetch_manager_records_lag`**:
- 3. **`kafka_connect_mirror_source_connector_record_age_ms_avg`**:
- 4. **`kafka_consumer_fetch_manager_fetch_latency_avg`**:
- 5. **`kafka_connect_source_task_source_record_active_count`**:

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> For more background on

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 33,232 |
| Java | 3,998 |
| Shell | 3,506 |
| Dockerfile | 2,980 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- pom.xml (capture: captured) — dependency clues: MM2Migration, maven-compiler-plugin
- CustomMM2ReplicationPolicy/pom.xml (capture: captured) — dependency clues: CustomMM2ReplicationPolicy, connect-mirror, junit-jupiter-engine, maven-compiler-plugin
- prometheus/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 34
- Forks at capture: 38
- Last updated: 2026-10-15T20:18:27Z
- Last pushed: 2026-10-15T20:18:22Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/mirrormaker2-msk-migration)
- [README](https://github.com/aws-samples/mirrormaker2-msk-migration/blob/master/README.md)
- [Issues](https://github.com/aws-samples/mirrormaker2-msk-migration/issues)
- [Releases](https://github.com/aws-samples/mirrormaker2-msk-migration/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
