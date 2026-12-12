# aws-samples/update-aws-ip-ranges

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/update-aws-ip-ranges](https://github.com/aws-samples/update-aws-ip-ranges)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/update-aws-ip-ranges/blob/main/README.md)
- README blob SHA: c4fb71acc5b3a914b0e9126eedf7a6b62e3a0b98
- README bytes captured: 16805
- README truncated at capture limit: False
- Repository ID: 588283226
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Lambda function that automatically create or update AWS resource with AWS service's IP ranges from the ip-ranges.json file. You can configure which service and region to get range. You can also configure to which resources you want to create or update with those ranges. It supports WAF IPSet and VPC Prefix List.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-12T01:57:08+00:00

### Short excerpt (up to 300 words)

> The CloudFormation template cloudformation/template.yml See CONTRIBUTING for more

### README headings

- Automatically update AWS resources with AWS IP Ranges
- Overview
- Supported resources
- Considerations
- Lambda configuration
- Setup
- Setup using CloudFormation
- 1. Validate CloudFormation template
- 2. Create CloudFormation stack
- 3. Create the packaged code
- 4. Update lambda package code
- Setup using Terraform
- 1. Initialize Terraform state
- 2. Validate Terraform template
- 3. Apply Terraform template
- After setup
- 1a. Trigger a test Lambda invocation with the AWS CLI
- 1b. Trigger a test Lambda invocation with the AWS Console
- 2. Reference resources
- 3. Clean-up
- Lambda function customization
- Troubleshooting
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> The CloudFormation template cloudformation/template.yml

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 45,190 |
| HCL | 9,867 |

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
- Stars at capture: 17
- Forks at capture: 7
- Last updated: 2026-01-07T02:32:58Z
- Last pushed: 2024-07-02T04:12:22Z
- Topics: aws, aws-iprange, aws-lambda, aws-vpc-prefix-list, aws-wafv2, aws-wafv2-ipset

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/update-aws-ip-ranges)
- [README](https://github.com/aws-samples/update-aws-ip-ranges/blob/main/README.md)
- [Issues](https://github.com/aws-samples/update-aws-ip-ranges/issues)
- [Releases](https://github.com/aws-samples/update-aws-ip-ranges/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
