# aws-samples/sample-terraform-module-for-iceberg-hidden-partition

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-terraform-module-for-iceberg-hidden-partition](https://github.com/aws-samples/sample-terraform-module-for-iceberg-hidden-partition)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-terraform-module-for-iceberg-hidden-partition/blob/main/README.md)
- README blob SHA: ce24a93475c5945e9c5e43ab8953975f064d4f64
- README bytes captured: 23362
- README truncated at capture limit: False
- Repository ID: 1164647374
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T07:53:46+00:00

### Short excerpt (up to 300 words)

> Apache Iceberg supports hidden **Declarative Partition Configuration**: Define TEMP_DIR=$(mktemp -d) && \ Terraform >= 1.0 AWS Only supports time-based transforms

### README headings

- Iceberg Hidden Partitioning for AWS Glue Tables
- Overview
- Key Features
- Architecture Diagram
- Prerequisites
- Project Structure
- Usage
- 1. Define Iceberg Tables with Partition Transforms
- glue-catalog/test_db/test1.yaml
- Hidden partition configuration
- 2. Configure Terraform Variables
- terraform.tfvars
- 3. Deploy Infrastructure
- Initialize Terraform
- Review planned changes
- Apply configuration
- 4. Verify Partition Configuration
- How It Works
- 1. Partition Transform Detection
- 2. Terraform Local-Exec Provisioner
- 3. Python Orchestrator Workflow
- Step 1: Verify Prerequisites
- Step 2: Parse Partition Configuration
- Example: {"updts": "day", "create_at": "month"}
- Step 3: Check Current Partitions via Athena
- Query: SHOW CREATE TABLE database.table
- Parses DDL to extract existing partition transforms
- Step 4: Compare and Decide
- Step 5: Create Temporary Glue Job
- Step 6: Trigger Glue Job

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> Apache Iceberg supports hidden

### Features and capabilities: Key Features

> **Declarative Partition Configuration**: Define

### Getting started and usage: Install boto3 in temp directory

> TEMP_DIR=$(mktemp -d) && \

### Technology and requirements: Prerequisites

> Terraform >= 1.0 AWS

### Limitations and security: Limitations

> Only supports time-based transforms

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 22,065 |
| HCL | 21,307 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-08-05T21:32:01Z
- Last pushed: 2026-03-05T07:27:31Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-terraform-module-for-iceberg-hidden-partition)
- [README](https://github.com/aws-samples/sample-terraform-module-for-iceberg-hidden-partition/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-terraform-module-for-iceberg-hidden-partition/issues)
- [Releases](https://github.com/aws-samples/sample-terraform-module-for-iceberg-hidden-partition/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
