# aws-samples/sample-aws-unified-data-platform

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-aws-unified-data-platform](https://github.com/aws-samples/sample-aws-unified-data-platform)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-aws-unified-data-platform/blob/main/README.md)
- README blob SHA: c768e7e5e185730e0d781cc90adfee643f039038
- README bytes captured: 14185
- README truncated at capture limit: False
- Repository ID: 1250043970
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T07:16:48+00:00

### Short excerpt (up to 300 words)

> The UDM (Unified Data **Event-Driven Architecture**: Automatically triggers **AWS Glue Jobs**: Data AWS Account with appropriate

### README headings

- UDM (Unified Data Model) Utility
- Overview
- Key Features
- Leveraging This Platform for AI/ML Workloads
- Architecture
- Data Flow
- Components
- Directory Structure
- Prerequisites
- Deployment
- Step 1: Prerequisites
- Verify prerequisites
- Step 2: Clone and Configure
- Create your environment config from the example
- Step 3: Set Up Config Files
- Notification config (required)
- EventBridge rules (required)
- Pipeline configs (add as needed)
- Downstream configs (add as needed)
- Step 4: Deploy Infrastructure
- Initialize Terraform
- Preview changes
- Deploy
- Step 5: Upload Pipeline Configs to S3
- Get your account ID and region
- Sync pipeline and downstream configs to S3
- Step 6: Run the Pipeline
- Trigger the pipeline via AWS CLI
- Step 7: Verify
- Check Step Function execution

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> The UDM (Unified Data

### Features and capabilities: Key Features

> **Event-Driven Architecture**: Automatically triggers

### Architecture and design: Components

> **AWS Glue Jobs**: Data

### Technology and requirements: Prerequisites

> AWS Account with appropriate

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 735,913 |
| HCL | 54,189 |
| Smarty | 12,708 |
| Shell | 1,745 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: PyYAML, aws-lambda-powertools, awswrangler, boto3, botocore, numpy, pandas, pyspark, python-dateutil, pytz, setuptools, typing_extensions
- src/udm/udm_whl/setup.py (capture: captured)
- tests/integration-tests/udm/requirements.txt (capture: captured) — dependency clues: PyYAML, boto3, pytest, pytest-asyncio
- tests/regression-testing/udm/requirements.txt (capture: captured) — dependency clues: PyYAML, boto3, pytest, pytest-asyncio
- src/lambda-layers/udm/pyyaml/requirements.txt (capture: captured) — dependency clues: PyYAML
- src/lambdas/udm/downstream_trigger/requirements.txt (capture: captured) — dependency clues: PyYAML

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 0
- Last updated: 2026-11-05T10:46:14Z
- Last pushed: 2026-08-19T00:21:07Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-aws-unified-data-platform)
- [README](https://github.com/aws-samples/sample-aws-unified-data-platform/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-aws-unified-data-platform/issues)
- [Releases](https://github.com/aws-samples/sample-aws-unified-data-platform/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
