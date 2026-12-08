# aws-samples/sample-aiml-security-assessment

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-aiml-security-assessment](https://github.com/aws-samples/sample-aiml-security-assessment)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-aiml-security-assessment/blob/main/README.md)
- README blob SHA: 91676bcfa550535f838f2a8581a2fb8b914c503d
- README bytes captured: 41775
- README truncated at capture limit: False
- Repository ID: 968835063
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

AI/ML and Generative AI Security Assessment Framework for AWS. Automatically audit Amazon Bedrock , SageMaker ,AgentCore, and Agent Registry workloads for security best practices

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T04:27:17+00:00

### Short excerpt (up to 300 words)

> **Executive Summary** with severity For the two-phase deployment The standard deployment runs *A serverless framework that

### README headings

- AWS AI/ML Security Assessment for Amazon Bedrock, Amazon SageMaker AI, Amazon Bedrock AgentCore, and AWS Agent Registry
- See It In Action
- Key Features
- Table of Contents
- What It Does
- Scope and Limitations
- Architecture
- Prerequisites
- Single-Account Deployment
- Multi-Account Deployment
- Step 1: Deploy Member Roles
- Step 2: Deploy Central Infrastructure
- Configuration
- Selecting Service Assessments
- Optional: Responsible AI GRC Checks (`EnableResponsibleAIGRCAssessment`)
- Optional: OWASP Top 10 for LLM Checks (`EnableOWASPAssessment`)
- Changes Since Last Assessment (`EnableAssessmentHistory`)
- Multi-Region Scanning
- Optional Security Policy Baselines
- Optional Read Permissions
- Upgrading an Existing Deployment
- How It Works
- Viewing Results
- Customization
- Permissions Required
- Documentation
- Contributing
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Key Features

> **Executive Summary** with severity

### Architecture and design: Architecture

> For the two-phase deployment

### Technology and requirements: Prerequisites

> The standard deployment runs

### Limitations and security: AWS AI/ML Security Assessment for Amazon Bedrock, Amazon SageMaker AI, Amazon Bedrock AgentCore, and AWS Agent Registry

> *A serverless framework that

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HTML | 15,983,816 |
| Python | 13,701,165 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- tests/requirements.txt (capture: captured) — dependency clues: beautifulsoup4, boto3, botocore, moto, pydantic, pytest, pytest-cov, pytest-mock, pyyaml, ripgrep
- aiml-security-assessment/functions/security/agent_registry_assessments/requirements.txt (capture: captured) — dependency clues: boto3, botocore, pydantic, typing-extensions
- aiml-security-assessment/functions/security/agentcore_assessments/requirements.txt (capture: captured) — dependency clues: boto3, botocore, pydantic, typing-extensions
- aiml-security-assessment/functions/security/bedrock_assessments/requirements.txt (capture: captured) — dependency clues: boto3, botocore, pydantic
- aiml-security-assessment/functions/security/cleanup_bucket/requirements.txt (capture: captured) — dependency clues: boto3, botocore
- aiml-security-assessment/functions/security/generate_consolidated_report/requirements.txt (capture: captured) — dependency clues: beautifulsoup4, boto3, botocore

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 51
- Forks at capture: 24
- Last updated: 2026-11-25T21:32:58Z
- Last pushed: 2026-11-17T15:12:08Z
- Topics: agent-registry, agentcore, agentic-ai-security, ai-security, amazon-bedrock, amazon-sagemaker, aws, aws-lambda, aws-security, genai, genai-security, generative-ai, ml-security, responsible-ai, risk-assessment, security-audit, security-scanner, serverless, step-functions, well-architected

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-aiml-security-assessment)
- [README](https://github.com/aws-samples/sample-aiml-security-assessment/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-aiml-security-assessment/issues)
- [Releases](https://github.com/aws-samples/sample-aiml-security-assessment/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
