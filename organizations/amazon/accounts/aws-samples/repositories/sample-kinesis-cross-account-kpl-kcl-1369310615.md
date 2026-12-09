# aws-samples/sample-kinesis-cross-account-kpl-kcl

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-kinesis-cross-account-kpl-kcl](https://github.com/aws-samples/sample-kinesis-cross-account-kpl-kcl)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-kinesis-cross-account-kpl-kcl/blob/main/README.md)
- README blob SHA: fe4c9bd1fbeb74f3403d76b41305fc4b50c2c5f4
- README bytes captured: 11375
- README truncated at capture limit: False
- Repository ID: 1369310615
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Cross-account Amazon Kinesis Data Streams sample using the Kinesis Producer Library (KPL) and Kinesis Client Library (KCL) across three AWS accounts.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:12:03+00:00

### Short excerpt (up to 300 words)

> **Account A (Producer)** runs Three AWS accounts (A This is sample code

### README headings

- Kinesis Cross-Account KPL/KCL Sample
- Architecture
- How the cross-account access works
- Prerequisites
- Deployment
- Step 1 — Stream stack (Account B)
- Step 2 — Producer stack (Account A)
- Step 3 — Consumer stack (Account C)
- Step 4 — Build and run on each instance
- Implementation notes
- Cleanup
- Security
- Contributing
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> **Account A (Producer)** runs

### Technology and requirements: Prerequisites

> Three AWS accounts (A

### Limitations and security: Security

> This is sample code

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 17,748 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- consumer/pom.xml (capture: captured) — dependency clues: amazon-kinesis-client, cross-account-kcl-consumer, maven-shade-plugin, slf4j-simple
- producer/pom.xml (capture: captured) — dependency clues: amazon-kinesis-producer, cross-account-kpl-producer, maven-shade-plugin, slf4j-simple, sts

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-10-15T12:49:59Z
- Last pushed: 2026-09-14T18:04:32Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-kinesis-cross-account-kpl-kcl)
- [README](https://github.com/aws-samples/sample-kinesis-cross-account-kpl-kcl/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-kinesis-cross-account-kpl-kcl/issues)
- [Releases](https://github.com/aws-samples/sample-kinesis-cross-account-kpl-kcl/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
