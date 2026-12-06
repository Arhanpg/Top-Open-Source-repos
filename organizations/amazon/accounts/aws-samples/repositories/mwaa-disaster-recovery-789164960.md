# aws-samples/mwaa-disaster-recovery

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/mwaa-disaster-recovery](https://github.com/aws-samples/mwaa-disaster-recovery)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/mwaa-disaster-recovery/blob/main/README.md)
- README blob SHA: ea4fa345919de08843b772a0369d9a950dbf88cc
- README bytes captured: 61323
- README truncated at capture limit: False
- Repository ID: 789164960
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Disaster recovery solution for Amazon Managed Workflows for Apache Airflow (MWAA)

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T23:19:44+00:00

### Short excerpt (up to 300 words)

> Amazon Managed Workflow for In this section, we Note that if you

### README headings

- MWAA Disaster Recovery
- Contents
- Introduction
- Architecture
- Backup and Restore
- BR Flow 1: Periodic Backup
- BR Flow 2: Recovery
- Warm Standby
- WS Flow 1: Periodic Backup
- WS Flow 2: Recovery
- Solution
- Prerequisites
- Software Requirements
- AWS Resources Needed Pre-Deployment
- Stack Parameters
- Required Parameters
- Optional Parameters
- Automated Updates to the Execution Role
- Automated Update to the VPC Security Group
- Step-By-Step Deployment Guide
- Bootstrap Your AWS Account
- Clone the Project
- Backup and Restore Tutorial
- BR-1: Create Necessary AWS Resources
- BR-2: Setup Local Virtual Environment
- BR-3: Setup Environment Variables
- BR-4: Build the Project
- BR-5: Deploy the Solution
- BR-6: Explore the Airflow UI
- BR-7: Manual Backup

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> Amazon Managed Workflow for

### Architecture and design: Architecture

> In this section, we

### Limitations and security: Automated Update to the VPC Security Group

> Note that if you

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 425,366 |
| Shell | 7,022 |
| Batchfile | 437 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: smart-open
- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, boto3, constructs, dataclasses_json, python-dotenv, smart-open
- assets/requirements.txt (capture: captured) — dependency clues: smart-open
- lib/functions/requirements.txt (capture: captured) — dependency clues: dataclasses_json

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 13
- Forks at capture: 8
- Last updated: 2026-09-20T12:28:22Z
- Last pushed: 2026-04-27T13:35:06Z
- Topics: airflow, disaster, dr, mwaa, recovery

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/mwaa-disaster-recovery)
- [README](https://github.com/aws-samples/mwaa-disaster-recovery/blob/main/README.md)
- [Issues](https://github.com/aws-samples/mwaa-disaster-recovery/issues)
- [Releases](https://github.com/aws-samples/mwaa-disaster-recovery/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
