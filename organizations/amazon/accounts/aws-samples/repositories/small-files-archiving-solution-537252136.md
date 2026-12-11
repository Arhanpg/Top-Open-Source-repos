# aws-samples/small-files-archiving-solution

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/small-files-archiving-solution](https://github.com/aws-samples/small-files-archiving-solution)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/small-files-archiving-solution/blob/main/README.md)
- README blob SHA: 92f8cb4bbf1b1185c24061ad573178472e6a5861
- README bytes captured: 47701
- README truncated at capture limit: False
- Repository ID: 537252136
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T10:33:58+00:00

### Short excerpt (up to 300 words)

> **Desktop GUI** — setup **Python 3.9+** (tested on File source (directory walk **With --compress (gzip), byte-range

### README headings

- Small Files Archiver → S3 + S3 Tables Manifest
- Desktop GUI — start here
- Key features
- 1. Overview
- Why bundle
- Architecture
- 2. Installation
- Test-verified: pyiceberg 0.11.1 / pyarrow 18.1.0 / boto3 1.39.17
- pyiceberg >= 0.12 needs the pyiceberg-core extra to append to the day-partitioned table (also verified: 0.12.0 / pyarrow 26.0.0 / boto3 1.43)
- 3. Usage
- Archive from an S3 bucket (`s3s3-archiver-s3tables-mp.py`)
- Running on EC2: two ways
- Key parameters
- `--scan-threads`
- serial enumeration cost
- same work fanned out over top-level subdirectories
- `--tar-storageclass` values
- `--max-files` (`--max-size`) vs `--batch-size`
- Manifest schema (S3 Tables)
- 4. Search and restore
- 4.1 Search — Athena or PyIceberg
- 4.2 Restore — extract an individual file via byte-range GET
- 5. Performance and cost (measured in the test environment)
- 5.1 Throughput
- 5.2 Object consolidation and request reduction
- 5.3 Cost comparison: individual objects vs bundled tars
- Upload part size (`--part-size`, GUI: *Upload part size*)
- 5.4 Integrity verification
- 6. Running several archivers at once
- Is the manifest still consistent?

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Key features

> **Desktop GUI** — setup

### Getting started and usage: 2. Installation

> **Python 3.9+** (tested on

### Architecture and design: Architecture

> File source (directory walk

### Limitations and security: Limitations and notes

> **With --compress (gzip), byte-range

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 572,776 |
| Shell | 17,638 |
| Go | 3,613 |
| HTML | 176 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- archiver/requirements.txt (capture: captured) — dependency clues: boto3, pyiceberg
- gui/requirements.txt (capture: captured) — dependency clues: PySide6, boto3, pyiceberg
- old/v2/requirements.txt (capture: captured) — dependency clues: boto3, pandas, setuptools, streamlit

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 9
- Forks at capture: 2
- Last updated: 2026-11-09T04:07:46Z
- Last pushed: 2026-11-06T04:25:30Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/small-files-archiving-solution)
- [README](https://github.com/aws-samples/small-files-archiving-solution/blob/main/README.md)
- [Issues](https://github.com/aws-samples/small-files-archiving-solution/issues)
- [Releases](https://github.com/aws-samples/small-files-archiving-solution/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
