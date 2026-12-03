# aws-samples/aws-tf-prowler-fargate

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-tf-prowler-fargate](https://github.com/aws-samples/aws-tf-prowler-fargate)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-tf-prowler-fargate/blob/main/README.md)
- README blob SHA: aa22c1bfccda69c9c8dee0840880b5cfa9c6b5a7
- README bytes captured: 25519
- README truncated at capture limit: False
- Repository ID: 483057461
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Terraform module to perform security assessment in AWS Organizations using Prowler on AWS Fargate.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-03T14:14:14+00:00

### Short excerpt (up to 300 words)

> This Terraform module helps Programmatically assess the security 1. main.tf Creates an The following prerequisites are prowler_container_sg_id = var.prowler_container_sg_id

### README headings

- Perform security assessment in AWS Organizations using Prowler on AWS Fargate and Terraform
- Description
- Features
- Architecture
- Solution overview
- Prerequisites
- Module Components
- Installation steps
- Download the Terraform code to an environment configured to access the AWS Organizations Management and member accounts.
- Create an Amazon ECR Repository
- Update Prowler Configuration File
- Build and push the Docker image to ECR.
- Update Terraform Configuration
- Deploy Terraform code
- Deploy the Prowler Cross-Account IAM Role
- Manually run the container task
- ![](./images/aws-tf-prowler-fargate.png)
- Check Prowler Scan Status
- Related Resources
- Provider Requirements
- Resources
- Input Variables
- Outputs
- Changelog
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Description

> This Terraform module helps

### Features and capabilities: Features

> Programmatically assess the security

### Architecture and design: Module Components

> 1. main.tf Creates an

### Technology and requirements: Prerequisites

> The following prerequisites are

### Limitations and security: Security Group must allow outbound access on Port 443 (HTTPS).

> prowler_container_sg_id = var.prowler_container_sg_id

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 22,014 |
| Shell | 6,050 |
| Dockerfile | 1,206 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 18
- Forks at capture: 5
- Last updated: 2026-09-07T11:27:28Z
- Last pushed: 2023-10-05T00:10:55Z
- Topics: aws, aws-organizations, fargate, prowler, security, security-assesment, security-audit

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-tf-prowler-fargate)
- [README](https://github.com/aws-samples/aws-tf-prowler-fargate/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-tf-prowler-fargate/issues)
- [Releases](https://github.com/aws-samples/aws-tf-prowler-fargate/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
