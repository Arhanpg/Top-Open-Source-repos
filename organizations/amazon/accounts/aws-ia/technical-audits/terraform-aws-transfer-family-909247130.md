# aws-ia/terraform-aws-transfer-family

- Company: Amazon
- Account: aws-ia
- Repository: https://github.com/aws-ia/terraform-aws-transfer-family
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-16T21:44:00+00:00

## Project purpose

This repository contains Terraform code which creates resources required to run a Transfer Family Server within AWS.

## Why this project is used

This repository contains Terraform code which creates resources required to run a Transfer Family Server within AWS.

## Core features

- Optional CloudWatch logging: Optional CloudWatch logging
  - Evidence: README.md#Logging Features
- Configurable log retention period (default: 30 days): Configurable log retention period (default: 30 days)
  - Evidence: README.md#Logging Features
- Automated IAM role and policy configuration for logging: Automated IAM role and policy configuration for logging
  - Evidence: README.md#Logging Features
- AWS managed logging policy attachment: AWS managed logging policy attachment
  - Evidence: README.md#Logging Features

## Technology stack

- Languages: HCL, Shell, Python, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-opentelemetry-distro, bedrock-agentcore, boto3, httpx, mcp, pypdf, strands-agents, strands-agents-tools
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .config/functional_tests/post-entrypoint-helpers.sh, .config/functional_tests/pre-entrypoint-helpers.sh, .config/static_tests/post-entrypoint-helpers.sh, .config/static_tests/pre-entrypoint-helpers.sh

## Setup and usage

- Quick Start: module "transfer_sftp" {
- Quick Start: source = "aws-ia/transfer-family/aws//modules/transfer-server"
- Quick Start: identity_provider = "SERVICE_MANAGED"
- Quick Start: Project = "File Transfer"
- Installation: To use these modules in your Terraform configuration:
- Installation: - Reference the modules in your Terraform code:
- Installation: module "transfer_server" {
- Installation: source = "aws-ia/transfer-family/aws//modules/transfer-server"

## Limitations and caveats

- Security Policy Support: Supports multiple AWS Transfer security policies including:
- Security Policy Support: - Standard policies (2018-11 through 2024-01)
- Security Policy Support: - FIPS-compliant policies
- Security Policy Support: - PQ-SSH Experimental policies
- Security Policy Support: - Restricted security policies
- Security - SSH host keys for validation: trusted_host_keys = [
- Security - SSH host keys for validation: "ssh-rsa AAAAB3NzaC1yc2EAAAA..."

## Evidence and provenance

- README: https://github.com/aws-ia/terraform-aws-transfer-family/blob/main/README.md
- README SHA: 1224941f61bf57b0470f234ad1cebbe34424ddfd
- Manifests: .project_automation/functional_tests/Dockerfile, .project_automation/publication/Dockerfile, .project_automation/static_tests/Dockerfile, examples/sftp-automated-workflows-agentcore/agent-source-code/classification_agent/requirements.txt, examples/sftp-automated-workflows-agentcore/agent-source-code/damage_assessment_agent/requirements.txt, examples/sftp-automated-workflows-agentcore/agent-source-code/document_extraction_agent/requirements.txt
- Sampled source files: .config/functional_tests/post-entrypoint-helpers.sh, .config/functional_tests/pre-entrypoint-helpers.sh, .config/static_tests/post-entrypoint-helpers.sh, .config/static_tests/pre-entrypoint-helpers.sh
- Git tree state: captured
- Evidence fingerprint: 60b599dc7dadc5f2bf339c709359b64c1d549410e30fe08305069137fbcdd3fb

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
