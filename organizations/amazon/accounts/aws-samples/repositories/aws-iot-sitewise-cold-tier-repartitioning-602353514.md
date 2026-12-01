# aws-samples/aws-iot-sitewise-cold-tier-repartitioning

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-iot-sitewise-cold-tier-repartitioning](https://github.com/aws-samples/aws-iot-sitewise-cold-tier-repartitioning)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-iot-sitewise-cold-tier-repartitioning/blob/main/README.md)
- README blob SHA: 83cc6ca8f98a4323f0d71342ee21364cd7911677
- README bytes captured: 11551
- README truncated at capture limit: False
- Repository ID: 602353514
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Code samples to re-partition the AWS IoT SiteWise cold storage tier data for improved Athena query performance

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T19:17:30+00:00

### Short excerpt (up to 300 words)

> This repo provides code 1. Configure AWS credentials

### README headings

- AWS IoT SiteWise cold tier Re-partitioning
- Table of contents
- About this Repo
- How does it work?
- Prerequisites
- How to use?
- 1) Configure
- 2) Prepare the dependencies for AWS Glue ETL jobs
- 3) Execute ETL jobs to re-partition IoT SiteWise cold tier data
- 4) Clean up the jobs
- Stages in a job
- 1) Download raw data from IoT SiteWise cold tier storage
- 2) Merge data into daily partitions
- 3) Upload re-partitioned data to target S3 bucket
- Improvements

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: About this Repo

> This repo provides code

### Technology and requirements: Prerequisites

> 1. Configure AWS credentials

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 33,296 |
| Makefile | 584 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- requirements.txt (capture: captured) — dependency clues: PyYAML, boto3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 1
- Last updated: 2026-02-04T22:04:55Z
- Last pushed: 2023-09-20T11:54:20Z
- Topics: iot-sitewise

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-iot-sitewise-cold-tier-repartitioning)
- [README](https://github.com/aws-samples/aws-iot-sitewise-cold-tier-repartitioning/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-iot-sitewise-cold-tier-repartitioning/issues)
- [Releases](https://github.com/aws-samples/aws-iot-sitewise-cold-tier-repartitioning/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
