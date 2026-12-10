# aws-samples/sample-operationalizing-least-privilege-iam-remediation

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-operationalizing-least-privilege-iam-remediation](https://github.com/aws-samples/sample-operationalizing-least-privilege-iam-remediation)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-operationalizing-least-privilege-iam-remediation/blob/main/README.md)
- README blob SHA: 033b27a31a9daeb68634ef4318d58b3141207617
- README bytes captured: 13137
- README truncated at capture limit: False
- Repository ID: 1362260241
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:49:01+00:00

### Short excerpt (up to 300 words)

> This solution automates the ✅ Dual-path remediation (IaC IAM Access Analyzer ↓ AWS Account with appropriate This solution is provided

### README headings

- Operationalizing least privilege: Automate IAM remediation through your CI/CD pipeline
- Overview
- Features
- Architecture
- Prerequisites
- Quick Start
- 1. Clone Repository
- 2. Install Dependencies
- Infrastructure dependencies (CDK)
- Lambda dependencies (bundled into the Lambda deployment package)
- 3. Copy Configuration Templates
- 4. Edit Configuration Files
- 5. Store Your CI/CD API Token in AWS Secrets Manager
- 6. Deploy Infrastructure
- Configuration
- Amazon Bedrock model selection
- Exclusions (config/exclusions.json)
- CI/CD Integration (config/ci_cd_config.json)
- Project Structure
- Deployment
- Using CDK
- Synthesize CloudFormation template
- Deploy to AWS
- Destroy resources (when done)
- Manual Deployment
- Usage
- Trigger Manually
- View Logs
- Monitor Metrics
- Security Considerations

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This solution automates the

### Features and capabilities: Features

> ✅ Dual-path remediation (IaC

### Architecture and design: Architecture

> IAM Access Analyzer ↓

### Technology and requirements: Prerequisites

> AWS Account with appropriate

### Limitations and security: Security Considerations

> This solution is provided

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 123,700 |
| Shell | 598 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- infrastructure/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs
- lambda/process_findings/requirements.txt (capture: captured) — dependency clues: boto3, requests

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-09-21T14:13:33Z
- Last pushed: 2026-09-14T15:13:20Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-operationalizing-least-privilege-iam-remediation)
- [README](https://github.com/aws-samples/sample-operationalizing-least-privilege-iam-remediation/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-operationalizing-least-privilege-iam-remediation/issues)
- [Releases](https://github.com/aws-samples/sample-operationalizing-least-privilege-iam-remediation/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
