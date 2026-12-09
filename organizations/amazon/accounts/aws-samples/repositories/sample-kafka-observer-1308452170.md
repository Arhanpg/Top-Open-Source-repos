# aws-samples/sample-kafka-observer

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-kafka-observer](https://github.com/aws-samples/sample-kafka-observer)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-kafka-observer/blob/main/README.md)
- README blob SHA: 5a9bfa46f8e51552a0166ff68f00642098b6f9a4
- README bytes captured: 22973
- README truncated at capture limit: False
- Repository ID: 1308452170
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Observer/Learner replicas for Apache Kafka — sync without joining the ISR; promote in seconds with zero data movement. Reference implementation with real-cluster evidence.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:09:15+00:00

### Short excerpt (up to 300 words)

> **Observer/Learner replicas for Apache The observer runs the

### README headings

- Why this exists
- What you get
- Architecture
- Quick start
- 1. Get clean Kafka source (3.7.1 shown; use 4.0.0/4.1.0 with the matching patch dir — see docs/multi-version.md)
- 2. Apply the patch (ZK-only: kafka-3.7.1-zk; combined ZK+KRaft: kafka-3.7.1-kraft;
- Kafka 4.x: kafka-4.0.0-kraft / kafka-4.1.0-kraft)
- 3. Build (needs JDK 17 with javac; ~1–3 min on 4 vCPUs)
- ./gradlew :core:jar :metadata:jar :storage:jar -x test   # KRaft / combined patches
- 4. Deploy: replace kafka_2.13-3.7.1.jar and kafka-storage-3.7.1.jar on every broker
- (KRaft: also kafka-metadata-*.jar, on controller nodes too),
- create /opt/kafka/observer.ids containing the observer broker ids, rolling restart.
- 5. Verify
- ZooKeeper vs KRaft
- Failure playbook
- Version support — the full real-machine matrix
- ZooKeeper mode (2.7 → 3.9)
- KRaft mode (3.7 → 4.3)
- Do I need a different patch per version?
- Tunable timing (all defaults, all configurable)
- Why 2.7 is the earliest supported version
- Operability
- Project layout
- Evidence-driven development
- FAQ
- Project status & versioning
- License & trademark note

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> **Observer/Learner replicas for Apache

### Architecture and design: Architecture

> The observer runs the

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 77,410 |
| Python | 73,633 |
| HCL | 16,896 |
| Dockerfile | 4,420 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- docker/Dockerfile (capture: captured)
- test/pyproject.toml (capture: captured) — dependency clues: pytest, pytest-timeout

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 4
- Forks at capture: 0
- Last updated: 2026-11-25T04:43:26Z
- Last pushed: 2026-09-02T19:01:02Z
- Topics: apache-kafka, aws, disaster-recovery, exactly-once, high-availability, kafka, multi-az, replication, sample-code

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-kafka-observer)
- [README](https://github.com/aws-samples/sample-kafka-observer/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-kafka-observer/issues)
- [Releases](https://github.com/aws-samples/sample-kafka-observer/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
