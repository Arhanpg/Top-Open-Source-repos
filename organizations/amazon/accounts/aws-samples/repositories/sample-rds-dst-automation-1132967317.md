# aws-samples/sample-rds-dst-automation

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-rds-dst-automation](https://github.com/aws-samples/sample-rds-dst-automation)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-rds-dst-automation/blob/main/README.md)
- README blob SHA: 533bf79e3ab3ff111e84b6632cb61d8bca0ec854
- README bytes captured: 23690
- README truncated at capture limit: False
- Repository ID: 1132967317
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:59:35+00:00

### Short excerpt (up to 300 words)

> This solution addresses the **Cross-account RDS resource management** **Original Windows:** Maintenance: sun:02:00-sun:03:00 1. **EventBridge** triggers Lambda Before deploying this solution, This solution implements several

### README headings

- Automating Amazon RDS Backup and Maintenance Windows for Daylight Saving Time Shifts
- Table of Contents
- Overview
- Solution Architecture
- Components
- Resource Processing
- Files
- Features
- Prerequisites
- Required AWS Permissions
- Deployment
- Option 1: Automated Deployment (Recommended)
- Step 1: Deploy Master Stack
- Deploy stack in eu-west-1, manage RDS instances in eu-west-1 and eu-central-1
- Deploy stack in ap-southeast-2, manage RDS instances in ap-southeast-2
- Step 2: Deploy Account Stack
- Step 3: Update Master Stack
- Option 2: Manual Deployment
- Step 1: Create Lambda Package
- Create deployment directory
- Create Lambda package
- Upload to S3
- Clean up (optional)
- Step 2: Deploy Master Stack
- Wait for the stack to complete
- Get the Lambda Execution Role ARN (needed for Step 3)
- Step 3: Deploy Account Stack
- Wait for the stack to complete
- Get the Account Role ARN (needed for Step 4)
- Step 4: Update Master Stack

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This solution addresses the

### Features and capabilities: Features

> **Cross-account RDS resource management**

### Getting started and usage: Time Window Examples

> **Original Windows:** Maintenance: sun:02:00-sun:03:00

### Architecture and design: Solution Architecture

> 1. **EventBridge** triggers Lambda

### Technology and requirements: Prerequisites

> Before deploying this solution,

### Limitations and security: Security

> This solution implements several

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 11,642 |
| Python | 10,528 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-03-06T14:52:00Z
- Last pushed: 2026-04-13T22:15:45Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-rds-dst-automation)
- [README](https://github.com/aws-samples/sample-rds-dst-automation/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-rds-dst-automation/issues)
- [Releases](https://github.com/aws-samples/sample-rds-dst-automation/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
