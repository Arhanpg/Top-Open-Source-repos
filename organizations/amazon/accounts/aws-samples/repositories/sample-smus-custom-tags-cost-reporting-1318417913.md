# aws-samples/sample-smus-custom-tags-cost-reporting

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-smus-custom-tags-cost-reporting](https://github.com/aws-samples/sample-smus-custom-tags-cost-reporting)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-smus-custom-tags-cost-reporting/blob/main/README.md)
- README blob SHA: 4552834e0ebbb1b289d9f1d57d08282f41b758e3
- README bytes captured: 7791
- README truncated at capture limit: False
- Repository ID: 1318417913
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:46:48+00:00

### Short excerpt (up to 300 words)

> pip install -r requirements.txt **Tags read from CloudTrail An SMUS domain AWS

### README headings

- SMUS Project Custom Tag Cost Reporting
- Problem
- Solution
- Architecture
- Prerequisites
- Deployment Guide
- Step 1: Deploy Infrastructure
- Install dependencies
- Set your account and region in app.py
- Edit: account="YOUR_ACCOUNT_ID", region="YOUR_REGION"
- Bootstrap CDK (first time only)
- Deploy
- Step 2: Activate Cost Allocation Tags
- Step 3: Update SageMaker Provisioning Role
- Step 4: Enable Custom Tags on Project Profile
- Step 5: Create CUR Data Export
- Step 6: Grant QuickSight Service Role Permissions
- Step 7: Set Up QuickSight Dataset
- Step 8: Build QuickSight Dashboard (Console)
- How It Works
- Tag Capture (automatic)
- CUR Enrichment (daily)
- Key Design Decisions
- Project Structure
- Testing with Sample Data
- Cleanup
- Delete QuickSight resources
- Delete CDK stack

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install dependencies

> pip install -r requirements.txt

### Architecture and design: Key Design Decisions

> **Tags read from CloudTrail

### Technology and requirements: Prerequisites

> An SMUS domain AWS

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 93,750 |
| Jupyter Notebook | 20,633 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, boto3, cdk-nag, constructs, hypothesis, pandas, pyarrow

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-08-07T13:56:53Z
- Last pushed: 2026-08-07T13:55:17Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-smus-custom-tags-cost-reporting)
- [README](https://github.com/aws-samples/sample-smus-custom-tags-cost-reporting/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-smus-custom-tags-cost-reporting/issues)
- [Releases](https://github.com/aws-samples/sample-smus-custom-tags-cost-reporting/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
