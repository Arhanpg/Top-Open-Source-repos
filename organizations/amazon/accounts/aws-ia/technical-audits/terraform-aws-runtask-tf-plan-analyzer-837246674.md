# aws-ia/terraform-aws-runtask-tf-plan-analyzer

- Company: Amazon
- Account: aws-ia
- Repository: https://github.com/aws-ia/terraform-aws-runtask-tf-plan-analyzer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T22:58:44+00:00

## Project purpose

Enhance your HashiCorp Cloud Platform Terraform (Terraform Cloud) workflows with AI-powered analysis using Amazon Bedrock. This module integrates seamlessly as a Run Task to provide:

## Why this project is used

Terraform plan analyzer using Amazon Bedrock

## Core features

- **AI-Powered Plan Summaries**: **AI-Powered Plan Summaries**
  - Evidence: README.md#Key Features
- Generate clear, natural language summaries of Terraform plan outputs: Generate clear, natural language summaries of Terraform plan outputs
  - Evidence: README.md#Key Features
- Quickly understand the impact of infrastructure changes: Quickly understand the impact of infrastructure changes
  - Evidence: README.md#Key Features
- **Extensible Analysis with Function Calling**: **Extensible Analysis with Function Calling**
  - Evidence: README.md#Key Features
- Leverage AI to perform additional analyses, such as AMI evaluation: Leverage AI to perform additional analyses, such as AMI evaluation
  - Evidence: README.md#Key Features
- Easily extend to other API-based tools and services: Easily extend to other API-based tools and services
  - Evidence: README.md#Key Features
- **Responsible AI Integration**: **Responsible AI Integration**
  - Evidence: README.md#Key Features
- Implement Amazon Bedrock guardrails tailored to your organization's policies: Implement Amazon Bedrock guardrails tailored to your organization's policies
  - Evidence: README.md#Key Features
- Ensure ethical and compliant AI usage in your infrastructure workflows: Ensure ethical and compliant AI usage in your infrastructure workflows
  - Evidence: README.md#Key Features
- **Secure Architecture**: **Secure Architecture**
  - Evidence: README.md#Key Features
- Designed for deployment in a dedicated AWS account: Designed for deployment in a dedicated AWS account
  - Evidence: README.md#Key Features
- Optional AWS WAF integration for enhanced endpoint protection: Optional AWS WAF integration for enhanced endpoint protection
  - Evidence: README.md#Key Features
- Adherence to AWS security best practices: Adherence to AWS security best practices
  - Evidence: README.md#Key Features
- **Seamless Terraform Cloud Integration**: **Seamless Terraform Cloud Integration**
  - Evidence: README.md#Key Features
- Operates as a native Run Task within your Terraform Cloud workflow: Operates as a native Run Task within your Terraform Cloud workflow
  - Evidence: README.md#Key Features

## Technology stack

- Languages: Python, HCL, Makefile, Smarty, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .config/functional_tests/post-entrypoint-helpers.sh, .config/functional_tests/pre-entrypoint-helpers.sh, .config/static_tests/post-entrypoint-helpers.sh, .config/static_tests/pre-entrypoint-helpers.sh

## Setup and usage

- Getting Started: For detailed setup instructions and best practices, please refer to the sections below:
- Getting Started: Enhance your Terraform workflows with AI-powered insights while maintaining security and responsible AI practices.
- Usage: * Build and package the Lambda files (needs make, python3 and pip3; the module also runs this during apply)
- Usage: * Enable Bedrock model access for Claude 3 Sonnet. Refer to this guide for more info.
- Usage: * Reference the examples/basic folder on how to use this module

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-ia/terraform-aws-runtask-tf-plan-analyzer/blob/main/README.md
- README SHA: 02c723de4eb19bf91d09090d94c34d92a0eaadc4
- Manifests: Makefile, lambda/runtask_callback/Makefile, lambda/runtask_callback/requirements.txt, lambda/runtask_edge/Makefile, lambda/runtask_edge/requirements.txt, lambda/runtask_eventbridge/Makefile
- Sampled source files: .config/functional_tests/post-entrypoint-helpers.sh, .config/functional_tests/pre-entrypoint-helpers.sh, .config/static_tests/post-entrypoint-helpers.sh, .config/static_tests/pre-entrypoint-helpers.sh
- Git tree state: captured
- Evidence fingerprint: 32693b1abd470dd83578594a4e167df32da79c58a0ccf401bdc85af69465b84c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
