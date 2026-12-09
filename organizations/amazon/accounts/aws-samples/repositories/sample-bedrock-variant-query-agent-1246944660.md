# aws-samples/sample-bedrock-variant-query-agent

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-bedrock-variant-query-agent](https://github.com/aws-samples/sample-bedrock-variant-query-agent)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-bedrock-variant-query-agent/blob/main/README.md)
- README blob SHA: ce937d72109fe7da53170e8f49005366d1066c4b
- README bytes captured: 24982
- README truncated at capture limit: False
- Repository ID: 1246944660
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T20:55:36+00:00

### Short excerpt (up to 300 words)

> pip install -r requirements.txt The following diagram shows Python 3.10 or later This sample follows AWS

### README headings

- Amazon Bedrock Variant Query Agent
- Example agent interactions
- Prerequisites
- IAM Permissions
- Amazon S3 Tables
- S3 (public 1000 Genomes bucket — read-only)
- Athena
- AWS Glue Data Catalog (required for Athena + S3 Tables)
- Amazon Bedrock
- Data Sources and Licensing
- 1000 Genomes Project
- Nirvana Annotations
- User Responsibility
- Setup
- 1. Install dependencies
- 2. Configure
- Amazon S3 Tables bucket ARN (required)
- AWS region where Amazon S3 Tables and Athena are deployed
- S3 prefix for Athena query results (must be writable by your IAM role)
- Athena/AWS Glue database name
- Amazon Bedrock model ID for the Strands agent
- Iceberg namespace (created automatically if it does not exist)
- Chromosomes to process (subset of the full genome for faster demo runs)
- 3. AWS Credentials
- Loading Data on EC2 (Recommended)
- Additional prerequisites for EC2 loading
- Step 1: Launch the instance
- Step 2: Run the loader
- Step 3: Terminate the instance when done
- Usage

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 1. Install dependencies

> pip install -r requirements.txt

### Architecture and design: Architecture

> The following diagram shows

### Technology and requirements: Prerequisites

> Python 3.10 or later

### Limitations and security: Security

> This sample follows AWS

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 204,173 |
| Jupyter Notebook | 23,454 |
| Shell | 3,399 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: boto3, ijson, pyarrow, pyiceberg, pyyaml, strands-agents

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-12-03T21:12:44Z
- Last pushed: 2026-06-09T00:56:47Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-bedrock-variant-query-agent)
- [README](https://github.com/aws-samples/sample-bedrock-variant-query-agent/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-bedrock-variant-query-agent/issues)
- [Releases](https://github.com/aws-samples/sample-bedrock-variant-query-agent/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
