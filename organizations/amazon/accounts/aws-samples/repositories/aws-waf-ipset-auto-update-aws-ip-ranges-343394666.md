# aws-samples/aws-waf-ipset-auto-update-aws-ip-ranges

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-waf-ipset-auto-update-aws-ip-ranges](https://github.com/aws-samples/aws-waf-ipset-auto-update-aws-ip-ranges)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-waf-ipset-auto-update-aws-ip-ranges/blob/main/README.md)
- README blob SHA: 78f07a432c2695fecc73f68a6f1a4f2b93586505
- README bytes captured: 8346
- README truncated at capture limit: False
- Repository ID: 343394666
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This project creates two regional WAF IP sets and automatically updates them with AWS service's IP ranges from the ip-ranges.json file. The ranges are configurable as well as the regions for EC2 ranges. Use cases include allowing CloudFront requests, Route53 health checker and EC2 IP range (which includes AWS Lambda and CloudWatch Synthetics).

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-04T09:01:21+00:00

### Short excerpt (up to 300 words)

> The CloudFormation template cloudformation/template.yml See CONTRIBUTING for more

### README headings

- Automatically update AWS WAF IP sets with AWS IP Ranges
- Overview
- Setup
- 1. Create an S3 bucket
- 2. Package the Lambda code
- 3. Upload the packaged code to S3
- 4. Create the CloudFormation stack
- 5a. Trigger a test Lambda invocation with the AWS CLI
- 5b. Trigger a test Lambda invocation with the AWS Console
- 6. Reference the IP sets in a web ACL rule or rule group
- 7. Clean-up
- Lambda function customization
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
| Python | 5,412 |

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
- Stars at capture: 25
- Forks at capture: 15
- Last updated: 2025-10-07T09:28:03Z
- Last pushed: 2022-06-08T12:35:25Z
- Topics: aws, aws-lambda, aws-waf

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-waf-ipset-auto-update-aws-ip-ranges)
- [README](https://github.com/aws-samples/aws-waf-ipset-auto-update-aws-ip-ranges/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-waf-ipset-auto-update-aws-ip-ranges/issues)
- [Releases](https://github.com/aws-samples/aws-waf-ipset-auto-update-aws-ip-ranges/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
