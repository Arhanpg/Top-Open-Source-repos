# aws-samples/service-catalog-engine-for-terraform-os

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/service-catalog-engine-for-terraform-os](https://github.com/aws-samples/service-catalog-engine-for-terraform-os)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/service-catalog-engine-for-terraform-os/blob/main/README.md)
- README blob SHA: f6cf32bf4211d19b3ca785eb3437a4b0251ce296
- README bytes captured: 25348
- README truncated at capture limit: False
- Repository ID: 595283949
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T10:16:34+00:00

### Short excerpt (up to 300 words)

> The Service Catalog Terraform 1. Install AWS SAM Each provisioning workflow consists If you see this

### README headings

- AWS Service Catalog Engine for Terraform
- Note on migration from `TERRAFORM_OPEN_SOURCE` to `EXTERNAL` product types
- Pre-requisites
- Install tools
- Automatically Install the Terraform Reference Engine
- Manually Install the Terraform Reference Engine
- Setup Your Environment
- Build the code
- Build the ServiceCatalogTerraformOSParameterParser function
- Create a python virtual environment
- Build the Lambda functions
- Deploying to an AWS Account
- Create the bootstrap bucket
- Deploy the Terraform CLI wrapper scripts
- Deploy the Terraform reference engine
- Replace Current EC2 Instances
- Troubleshooting Installation Errors
- Security Group Replacement
- NOTE: Consider following the below steps if you are attempting to update an already in-use installation
- Create and Provision a Service Catalog Product
- Create a Product
- Add a Launch Role
- Grant Access to the Product
- Provision the Product
- Architecture Overview
- Purpose
- What is an External Product Engine?
- Service Catalog Terraform Parameter Parser
- Usages
- Artifact Specification

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Purpose

> The Service Catalog Terraform

### Getting started and usage: Install tools

> 1. Install AWS SAM

### Architecture and design: Provisioning Workflow Components

> Each provisioning workflow consists

### Limitations and security: Security Group Replacement

> If you see this

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 235,587 |
| Go | 39,373 |
| Shell | 7,224 |
| Makefile | 251 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- wrapper-scripts/setup.py (capture: captured)
- lambda-functions/provisioning-operations-handler/requirements.txt (capture: captured) — dependency clues: boto3, botocore
- lambda-functions/state_machine_lambdas/requirements.txt (capture: captured) — dependency clues: boto3, botocore
- lambda-functions/terraform_open_source_parameter_parser/Makefile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 145
- Forks at capture: 49
- Last updated: 2026-12-05T01:30:26Z
- Last pushed: 2024-05-22T12:58:49Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/service-catalog-engine-for-terraform-os)
- [README](https://github.com/aws-samples/service-catalog-engine-for-terraform-os/blob/main/README.md)
- [Issues](https://github.com/aws-samples/service-catalog-engine-for-terraform-os/issues)
- [Releases](https://github.com/aws-samples/service-catalog-engine-for-terraform-os/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
