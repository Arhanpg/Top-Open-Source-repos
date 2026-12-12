# aws-ia/terraform-aws-ec2-image-builder

- Company: Amazon
- Account: aws-ia
- Repository: https://github.com/aws-ia/terraform-aws-ec2-image-builder
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T03:00:19+00:00

## Project purpose

This terraform module can be used to deploy AWS EC2 Image Builder.

## Why this project is used

Terraform module for EC2 Image Builder

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .config/functional_tests/post-entrypoint-helpers.sh, .config/functional_tests/pre-entrypoint-helpers.sh, .config/static_tests/post-entrypoint-helpers.sh, .config/static_tests/pre-entrypoint-helpers.sh

## Setup and usage

- Usage: The example below builds an EC2 Image using EC2 Image Builder in an existing VPC and Subnets.
- Usage: EC2 Image Builder simplifies the building, testing, and deployment of Virtual Machine and container images for use on AWS or on-premises.
- Usage: EC2 Image Builder supporting resources EC2 Key Pair, IAM role and Security groups are created by this module by default.
- Usage: This module allows you to bring your own EC2 Key Pair, additional IAM Policy and Security group.
- Usage: The following is a basic example, see examples folder for more complete examples:
- Usage: module "ec2-image-builder" {
- Usage: source = "aws-ia/ec2-image-builder/aws"
- Usage: name = "basic-ec2-image"

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-ia/terraform-aws-ec2-image-builder/blob/main/README.md
- README SHA: e513aa085f8583b6fe5a5b6e7759b4274d48efce
- Manifests: .project_automation/functional_tests/Dockerfile, .project_automation/publication/Dockerfile, .project_automation/static_tests/Dockerfile
- Sampled source files: .config/functional_tests/post-entrypoint-helpers.sh, .config/functional_tests/pre-entrypoint-helpers.sh, .config/static_tests/post-entrypoint-helpers.sh, .config/static_tests/pre-entrypoint-helpers.sh
- Git tree state: captured
- Evidence fingerprint: d108d2fda09b097b1eb88deadc2dd27b6ce02e3690875ab90c55afd89a9ff5c1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
