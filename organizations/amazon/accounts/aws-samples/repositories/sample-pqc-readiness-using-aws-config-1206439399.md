# aws-samples/sample-PQC-Readiness-using-AWS-Config

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-PQC-Readiness-using-AWS-Config](https://github.com/aws-samples/sample-PQC-Readiness-using-AWS-Config)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-PQC-Readiness-using-AWS-Config/blob/main/README.md)
- README blob SHA: 825437ae80311672a454feee89f8a7f7b87b1165
- README bytes captured: 19010
- README truncated at capture limit: False
- Repository ID: 1206439399
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:21:25+00:00

### Short excerpt (up to 300 words)

> aws configservice get-compliance-summary-by-config-rule --region Before deploying, ensure you **PQC-ready policies** contain _PQ_

### README headings

- PQC Readiness Scanner using AWS Config
- Table of Contents
- Quick Start (Single Account)
- Prerequisites
- Deployment Steps
- Step 1: Clone and Build
- Step 2: Deploy to One or More Regions
- Make script executable (first time only)
- Deploy to a single region
- Deploy to multiple regions
- Multi-Account Deployment (Organizations)
- Prerequisite: Shared S3 Bucket
- Create the shared S3 bucket (run from management/central account)
- Step 1: Build and Upload Lambda Packages to S3
- Make script executable (first time only)
- Build, package, upload to S3, and generate resolved template
- Step 2: Deploy Lambda Functions via StackSets
- Create StackSet (--region sets the StackSet "home region" where it is managed)
- Deploy stack instances to member accounts
- --regions = target regions where Lambda functions are deployed in member accounts
- --region  = must match the StackSet home region above
- Step 3: Deploy Organization Conformance Pack
- Viewing Results (Organizations)
- Conformance Pack View
- Individual Rules View
- AWS CLI
- Get compliance summary for all rules
- Get detailed results for a specific rule
- Trigger manual evaluation
- Architecture

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Get compliance summary for all rules

> aws configservice get-compliance-summary-by-config-rule --region

### Technology and requirements: Prerequisites

> Before deploying, ensure you

### Limitations and security: Recommended Security Policies

> **PQC-ready policies** contain _PQ_

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 32,514 |
| Shell | 25,680 |
| Smarty | 4,872 |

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
- Stars at capture: 6
- Forks at capture: 4
- Last updated: 2026-12-03T15:10:04Z
- Last pushed: 2026-08-17T20:18:46Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-PQC-Readiness-using-AWS-Config)
- [README](https://github.com/aws-samples/sample-PQC-Readiness-using-AWS-Config/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-PQC-Readiness-using-AWS-Config/issues)
- [Releases](https://github.com/aws-samples/sample-PQC-Readiness-using-AWS-Config/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
