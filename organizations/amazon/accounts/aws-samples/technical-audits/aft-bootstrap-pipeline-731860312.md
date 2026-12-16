# aws-samples/aft-bootstrap-pipeline

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/aft-bootstrap-pipeline
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-16T21:51:10+00:00

## Project purpose

This repository introduces a streamlined and secure method for deploying Account Factory for Terraform (AFT) within the management account of AWS Organizations. Our approach centers around a CloudFormation template that simplifies and automates the AFT setup process. The template creates a Terraform pipeline, designed for ease of adaptability and maintenance.

## Why this project is used

This repository contains the infrastructure as code to bootstrap your AWS Control Tower Account Factory for Terraform (AFT) following the best practices.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, HCL
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: code/lambda/gen_files.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Limitations: - Resource Limitations: Be aware of the AWS resource limits in your account. The deployment may create multiple resources, and hitting service limits could impede the process.
- Limitations: - Version Compatibility: The template is designed for specific versions of Terraform and AWS services. Upgrading or changing versions may require template modifications.
- Limitations: - Self-managed VCSs: This template doesn't support self-managed VCS services, such as GitHub Enterprise.
- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/aft-bootstrap-pipeline/blob/main/README.md
- README SHA: dc047289d40e94668c955731bf93111f4918fa8d
- Manifests: none
- Sampled source files: code/lambda/gen_files.py
- Git tree state: captured
- Evidence fingerprint: 67cee2a076dc4b6a99a3483cb4ebef7b185f51321cfd7c25117ed87f629ffe05

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
