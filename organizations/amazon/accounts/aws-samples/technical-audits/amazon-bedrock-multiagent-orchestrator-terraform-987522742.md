# aws-samples/amazon-bedrock-multiagent-orchestrator-terraform

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-bedrock-multiagent-orchestrator-terraform
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:30:05+00:00

## Project purpose

This Terraform module creates a reusable blueprint for deploying a multi-agent AI system on AWS using Amazon Bedrock and a supervisor-child architecture. The system consists of a supervisor agent that handles initial interactions and delegates tasks to specialized child agents.

## Why this project is used

This Terraform module creates a reusable blueprint for deploying a multi-agent AI system on AWS using Amazon Bedrock and a supervisor-child architecture. The system consists of a supervisor agent that handles initial interactions and delegates tasks to specialized child agents.

## Core features

- Configurable number of child agents: Configurable number of child agents
  - Evidence: README.md#Features
- Customizable agent instructions and specialties: Customizable agent instructions and specialties
  - Evidence: README.md#Features
- Flexible model selection for each agent: Flexible model selection for each agent
  - Evidence: README.md#Features
- Optional knowledge base integration: Optional knowledge base integration
  - Evidence: README.md#Features
- State management for conversation context: State management for conversation context
  - Evidence: README.md#Features
- IAM roles and policies for secure operation: IAM roles and policies for secure operation
  - Evidence: README.md#Features

## Technology stack

- Languages: HCL, JavaScript, Smarty, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-sdk
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lambda/agent_router/index.js, lambda/temp_agent_router/index.js, scripts/package_lambda.sh

## Setup and usage

- Usage: module "multi_agent_ai" {
- Usage: source = "github.com/your-org/multi-agent-ai-blueprint"
- Usage: name_prefix = "my-ai-system"

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-bedrock-multiagent-orchestrator-terraform/blob/main/README.md
- README SHA: 01d62525f3507a5c23b6f64261776a38120e3d85
- Manifests: lambda/agent_router/package.json
- Sampled source files: lambda/agent_router/index.js, lambda/temp_agent_router/index.js, scripts/package_lambda.sh
- Git tree state: captured
- Evidence fingerprint: 623b5b4f809b5bfdcaea9e9a5c7406d0f72bb1794fa7c03bac0b37b4e3e4e8e8

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
