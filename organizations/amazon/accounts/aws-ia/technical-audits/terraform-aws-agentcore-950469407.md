# aws-ia/terraform-aws-agentcore

- Company: Amazon
- Account: aws-ia
- Repository: https://github.com/aws-ia/terraform-aws-agentcore
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-11T11:23:20+00:00

## Project purpose

Terraform module for creating and managing Amazon Bedrock AgentCore resources. AgentCore is AWS's managed service for running AI agents - you provide the agent code, AWS runs it for you.

## Why this project is used

Terraform module for creating and managing Amazon Bedrock AgentCore resources. AgentCore is AWS's managed service for running AI agents - you provide the agent code, AWS runs it for you.

## Core features

- Dynamic Runtime Creation (CODE and CONTAINER types): Dynamic Runtime Creation (CODE and CONTAINER types)
  - Evidence: README.md#Features
- Dynamic Runtime Endpoint Creation: Dynamic Runtime Endpoint Creation
  - Evidence: README.md#Features
- Dynamic Memory Creation with Multiple Strategies: Dynamic Memory Creation with Multiple Strategies
  - Evidence: README.md#Features
- Dynamic Gateway Creation with MCP Protocol Support: Dynamic Gateway Creation with MCP Protocol Support
  - Evidence: README.md#Features
- Dynamic Code Interpreter Creation: Dynamic Code Interpreter Creation
  - Evidence: README.md#Features
- Dynamic Browser Creation: Dynamic Browser Creation
  - Evidence: README.md#Features
- Automatic ARM64 Build Pipeline for CODE Runtimes via Terraform Actions: Automatic ARM64 Build Pipeline for CODE Runtimes via Terraform Actions
  - Evidence: README.md#Features
- Automatic ARM64 Container Builds via CodeBuild using Terraform Actions: Automatic ARM64 Container Builds via CodeBuild using Terraform Actions
  - Evidence: README.md#Features
- IAM Role Management with Appropriate Permissions: IAM Role Management with Appropriate Permissions
  - Evidence: README.md#Features
- VPC and Public Network Mode Support: VPC and Public Network Mode Support
  - Evidence: README.md#Features
- JWT and IAM Authorization Support: JWT and IAM Authorization Support
  - Evidence: README.md#Features

## Technology stack

- Languages: HCL, Shell, Dockerfile, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: bedrock-agentcore
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .config/functional_tests/post-entrypoint-helpers.sh, .config/functional_tests/pre-entrypoint-helpers.sh, .config/static_tests/post-entrypoint-helpers.sh, .config/static_tests/pre-entrypoint-helpers.sh

## Setup and usage

- Basic Usage - Create Runtime with Endpoint: source = "aws-ia/agentcore/aws"
- Basic Usage - Create Runtime with Endpoint: code_source_path = "./agent"
- Basic Usage - Create Runtime with Endpoint: code_entry_point = ["agent.py"]
- Basic Usage - Create Runtime with Endpoint: code_runtime = "PYTHON_3_11"
- Basic Usage - Create Runtime with Endpoint: description = "My AI agent runtime"
- Basic Usage - Create Runtime with Endpoint: create_endpoint = true
- Basic Usage - Create Memory with Strategies: source = "aws-ia/agentcore/aws"
- Basic Usage - Create Memory with Strategies: description = "Memory for my agent"

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-ia/terraform-aws-agentcore/blob/main/README.md
- README SHA: 07c2b1083a989d2cee427b6398fa662f95178760
- Manifests: Makefile, .project_automation/functional_tests/Dockerfile, .project_automation/publication/Dockerfile, .project_automation/static_tests/Dockerfile, examples/basic-code-runtime/src/requirements.txt, examples/basic-container-runtime/src/Dockerfile
- Sampled source files: .config/functional_tests/post-entrypoint-helpers.sh, .config/functional_tests/pre-entrypoint-helpers.sh, .config/static_tests/post-entrypoint-helpers.sh, .config/static_tests/pre-entrypoint-helpers.sh
- Git tree state: captured
- Evidence fingerprint: 282a3fd0847b57809b30fd82b3ba162392a5e178c254629b61c107129d9a9928

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
