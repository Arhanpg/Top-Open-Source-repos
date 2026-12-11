# aws-samples/sample-terraform-drift-detection

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-terraform-drift-detection](https://github.com/aws-samples/sample-terraform-drift-detection)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-terraform-drift-detection/blob/main/README.md)
- README blob SHA: 5d033c69286cff39164dabd57ca0c2cc929534b2
- README bytes captured: 9610
- README truncated at capture limit: False
- Repository ID: 1249275298
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T07:52:10+00:00

### Short excerpt (up to 300 words)

> A serverless pipeline that AWS account with appropriate CodeBuild uses least-privilege IAM

### README headings

- Terraform Drift Detection and Auto-Remediation
- Overview
- Repository structure
- Prerequisites
- Quick start
- 1. Create state backend
- 2. Deploy target infrastructure
- Uncomment and configure the backend block in main.tf with your values:
- bucket         = "<YOUR_STATE_BUCKET>"      (e.g. terraform-drift-detect-state-123456789012)
- key            = "target-infra/terraform.tfstate"
- region         = "<YOUR_REGION>"            (e.g. us-east-1)
- dynamodb_table = "terraform-drift-detect-locks"
- 3. Package and upload source for CodeBuild
- 4. Deploy the pipeline
- Edit terraform.tfvars with your values
- 5. Test drift detection
- Introduce drift
- Test classifier locally
- Or trigger the full pipeline
- 6. Cleanup
- Drift classification rules
- Configuration
- Security
- Design decisions and limitations
- Human approval gate
- Mixed severity handling
- Failed remediation
- License
- Security

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> A serverless pipeline that

### Technology and requirements: Prerequisites

> AWS account with appropriate

### Limitations and security: Security

> CodeBuild uses least-privilege IAM

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 33,131 |
| Python | 10,645 |
| Shell | 3,189 |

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
- Stars at capture: 2
- Forks at capture: 1
- Last updated: 2026-11-27T05:01:06Z
- Last pushed: 2026-06-04T08:46:43Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-terraform-drift-detection)
- [README](https://github.com/aws-samples/sample-terraform-drift-detection/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-terraform-drift-detection/issues)
- [Releases](https://github.com/aws-samples/sample-terraform-drift-detection/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
