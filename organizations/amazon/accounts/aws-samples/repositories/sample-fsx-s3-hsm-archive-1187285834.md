# aws-samples/sample-FSx-S3-HSM-Archive

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-FSx-S3-HSM-Archive](https://github.com/aws-samples/sample-FSx-S3-HSM-Archive)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-FSx-S3-HSM-Archive/blob/main/README.md)
- README blob SHA: 5b1bf5134009a8e8799cc0cdf16b84e8b0e55a7a
- README bytes captured: 25864
- README truncated at capture limit: False
- Repository ID: 1187285834
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

 Explicit HSM for Amazon FSx to S3 Glacier with stub files preserving directory structure

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T15:38:27+00:00

### Short excerpt (up to 300 words)

> S3Arc enables explicit, policy-driven pip install -r requirements.txt ┌─────────────────┐ s3archive ┌──────────────────────────────────────┐ │ Python 3.9+ (AL2023, RHEL

### README headings

- S3Arc - Explicit HSM for Amazon FSx to S3
- Overview
- Architecture
- Quick Start
- 1. Tag your FSx filesystem with the archive bucket name
- 2. Archive a file (uploads to S3, replaces original with a small .s3arc stub)
- 3. See what's archived
- 4. Bring it back (downloads from S3, restores original, removes stub)
- Prerequisites
- Installation
- Clone the repository
- Create virtual environment
- Install dependencies
- Test Environment
- Configuration
- Storage Tiers
- Usage
- Archive files
- Archive a single file (default: online/GIR)
- Archive to online tier (Glacier Instant Retrieval)
- Archive to offline tier (Glacier Deep Archive)
- Archive entire directory as single compressed archive
- Archive aggregate to offline tier (recommended for long-term storage)
- Dry run — show what would be archived
- Disable progress indicator
- Use more workers for many small files
- Use fewer workers for large files or limited bandwidth
- Recall files
- Recall a single stub
- Recall an aggregate archive

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> S3Arc enables explicit, policy-driven

### Getting started and usage: Install dependencies

> pip install -r requirements.txt

### Architecture and design: Architecture

> ┌─────────────────┐ s3archive ┌──────────────────────────────────────┐ │

### Technology and requirements: Prerequisites

> Python 3.9+ (AL2023, RHEL

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 79,740 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: boto3
- requirements.txt (capture: captured) — dependency clues: boto3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-04-24T18:22:20Z
- Last pushed: 2026-04-30T17:05:14Z
- Topics: archival, archive, fsx-lustre, fsx-ontap, glacier, s3, stubbing, stubs, tiering

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-FSx-S3-HSM-Archive)
- [README](https://github.com/aws-samples/sample-FSx-S3-HSM-Archive/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-FSx-S3-HSM-Archive/issues)
- [Releases](https://github.com/aws-samples/sample-FSx-S3-HSM-Archive/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
