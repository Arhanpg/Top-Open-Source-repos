# aws-samples/sample-snapshot-replicator

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-snapshot-replicator](https://github.com/aws-samples/sample-snapshot-replicator)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-snapshot-replicator/blob/main/README.md)
- README blob SHA: 5a3f7d52ae402c892ff8e7a90d2721d51b602191
- README bytes captured: 22874
- README truncated at capture limit: False
- Repository ID: 1465554413
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample Rust CLI that replicates Amazon EBS snapshots across AWS partitions (Commercial, GovCloud, China, European Sovereign Cloud) using the EBS Direct APIs, where CopySnapshot can't cross the partition boundary. Supports incremental copies, KMS encryption on the target, and resume after interruption.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:48:00+00:00

### Short excerpt (up to 300 words)

> 1. **Validation**: Validates source Rust 1.94.1 or later **Encryption**: By default, cross-region

### README headings

- Sample: Cross-Partition EBS Snapshot Replication
- What this sample demonstrates
- Supported AWS Partitions
- Deployment and Networking
- Cost
- Prerequisites
- Building
- Usage
- Same-partition cross-region replication
- Cross-partition replication
- Commercial to GovCloud
- Commercial to European Sovereign Cloud
- With performance tuning
- Incremental replication
- Command-Line Options
- Performance Tuning
- Permissions
- Source Partition IAM Permissions
- Target Partition IAM Permissions
- Encryption
- How encryption is handled
- Destination encryption and KMS key behavior
- Encryption examples
- Encrypt with the target account's default EBS key
- Encrypt with a specific target KMS key (implies --encrypt)
- Required KMS permissions
- Unencrypted snapshots
- How It Works
- Automatic resume
- Creating an AMI from a Replicated Snapshot

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: How It Works

> 1. **Validation**: Validates source

### Technology and requirements: Prerequisites

> Rust 1.94.1 or later

### Limitations and security: Limitations

> **Encryption**: By default, cross-region

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Rust | 181,604 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Cargo.toml (capture: captured) — dependency clues: aws-config, aws-sdk-ebs, aws-sdk-ec2, base64, clap, env_logger, futures, indicatif, log, sha2, thiserror, tokio

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-24T12:38:50Z
- Last pushed: 2026-12-02T11:36:01Z
- Topics: amazon-ebs, aws, aws-sdk-rust, ebs-direct-apis, ebs-snapshots, rust, sample-code

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-snapshot-replicator)
- [README](https://github.com/aws-samples/sample-snapshot-replicator/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-snapshot-replicator/issues)
- [Releases](https://github.com/aws-samples/sample-snapshot-replicator/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
