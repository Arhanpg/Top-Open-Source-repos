# aws-ia/terraform-aws-mwaa

- Company: Amazon
- Account: aws-ia
- Repository: https://github.com/aws-ia/terraform-aws-mwaa
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-13T08:55:53+00:00

## Project purpose

This terraform module can be used to deploy Amazon Managed Workflows for Apache Airflow(MWAA) environment.

## Why this project is used

Terraform module for Amazon MWAA(Apache Airflow)

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL, Go
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

- Usage: The example below builds Amazon MWAA environment with existing VPC and Private Subnets.
- Usage: Amazon MWAA supporting resources S3 bucket, IAM role and Security groups created by this module by default.
- Usage: This module allows you to bring your own S3 bucket, IAM role and Security group.
- Usage: source = "aws-ia/mwaa/aws"
- Usage: airflow_version = "2.2.2"
- Usage: environment_class = "mw1.medium"
- Usage: private_subnet_ids = [" "," "]
- Usage: webserver_access_mode = "PUBLIC_ONLY" # Default PRIVATE_ONLY for production environments

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-ia/terraform-aws-mwaa/blob/main/README.md
- README SHA: 7a6e0c9bc0670158da888fd4b648732cbfd4f986
- Manifests: examples/basic/mwaa/requirements.txt
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: f4d70e92837ba3f5962541faec3198fb9cdce0d87f0073dc49a58aa09d26e950

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
