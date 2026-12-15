# aws-samples/sample-app-backups-on-s3

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-app-backups-on-s3](https://github.com/aws-samples/sample-app-backups-on-s3)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-app-backups-on-s3/blob/main/README.md)
- README blob SHA: 7b4e5b49faaf4fcf1eb741f81371c594b2291051
- README bytes captured: 20104
- README truncated at capture limit: False
- Repository ID: 1493115417
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Back up an app's database and uploads to Amazon S3 with Object Lock, Glacier storage classes and a scheduled restore drill.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-15T06:48:47+00:00

### Short excerpt (up to 300 words)

> infra/bucket-setup.sh amzn-s3-demo-backup-bucket GOVERNANCE 30 Nightly, each track: 1. An AWS account and

### README headings

- sample-app-backups-on-s3
- Contents
- The problem
- Architecture
- Prerequisites
- Step 1: create the backup bucket
- Use your own bucket name: the amzn-s3-demo- prefix is reserved for examples.
- Step 2: nightly backup
- Step 3: lifecycle and Object Lock
- Step 4: the restore drill
- Choosing a track
- RPO / RTO
- Retention, legal holds, and migration
- When to use AWS Backup for S3 instead
- Costs
- Archiving small backups costs more than leaving them in Standard
- Superseded uploads
- Dumps under `backups/` never expire
- Cleanup

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Use your own bucket name: the amzn-s3-demo- prefix is reserved for examples.

> infra/bucket-setup.sh amzn-s3-demo-backup-bucket GOVERNANCE 30

### Architecture and design: Architecture

> Nightly, each track: 1.

### Technology and requirements: Prerequisites

> An AWS account and

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 160,548 |
| Python | 7,882 |
| Dockerfile | 3,300 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- drill/lambda/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-12-11T19:57:25Z
- Last pushed: 2026-12-11T19:53:06Z
- Topics: amazon-s3, aws, aws-lambda, backup, glacier, object-lock, rclone, restic, sample

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-app-backups-on-s3)
- [README](https://github.com/aws-samples/sample-app-backups-on-s3/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-app-backups-on-s3/issues)
- [Releases](https://github.com/aws-samples/sample-app-backups-on-s3/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
