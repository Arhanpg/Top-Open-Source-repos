# aws-samples/sample-chatbot-with-confluence-documents

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-chatbot-with-confluence-documents](https://github.com/aws-samples/sample-chatbot-with-confluence-documents)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-chatbot-with-confluence-documents/blob/main/README.md)
- README blob SHA: f428506a0cfb3260f8f345f1dfb3d0368e2ff996
- README bytes captured: 29356
- README truncated at capture limit: False
- Repository ID: 1084325086
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T21:35:12+00:00

### Short excerpt (up to 300 words)

> A solution that automatically ./code/scripts/setup.sh This deployable solution consists **Bedrock Model Access**: Ensure ./code/scripts/setup-for-dev.sh The setup-for-dev.sh script

### README headings

- 🎯 What This Solution Does
- 🏗️ Architecture
- Prerequisites
- Required AWS Services & Permissions
- Required Software
- AWS Account Requirements
- Confluence Requirements
- Network Requirements
- 🛠️ Setup Guide
- Step 1: Create Bedrock Knowledge Base
- Step 2: Set up IAM Permission
- Step 3: Clone and Initialize
- Clone the repository
- Run setup script (installs Terraform, creates Python venv, installs dependencies)
- Optional: For development with security scanning tools
- Step 4: Deploy Infrastructure
- Run interactive deployment script
- Run interactive deployment script for ingestion part only
- Run interactive deployment script for chatbot part only
- Step 5: Configure Confluence API Token
- Upload your Confluence API token securely
- Step 6: Enable Automatic Ingestion
- Enable the EventBridge rule to start automatic syncing
- Step 7: Test the Chatbot
- Launch the Streamlit web interface
- Usage Instructions
- Available Scripts
- Core Deployment Scripts
- Modular Deployment Scripts
- Configuration Scripts

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> A solution that automatically

### Getting started and usage: Run setup script (installs Terraform, creates Python venv, installs dependencies)

> ./code/scripts/setup.sh

### Architecture and design: 🏗️ Architecture

> This deployable solution consists

### Technology and requirements: AWS Account Requirements

> **Bedrock Model Access**: Ensure

### Limitations and security: Optional: For development with security scanning tools

> ./code/scripts/setup-for-dev.sh The setup-for-dev.sh script

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 158,528 |
| Shell | 41,004 |
| HCL | 34,364 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- code/requirements.txt (capture: captured) — dependency clues: PyYAML, bedrock-agentcore, bedrock-agentcore-starter-toolkit, boto3, botocore, langchain-aws, langchain-core, langgraph, streamlit, urllib3
- code/services/chatbot/requirements.txt (capture: captured) — dependency clues: PyYAML, bedrock-agentcore, bedrock-agentcore-starter-toolkit, bleach, boto3, botocore, langchain-aws, langchain-core, langgraph

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 1
- Last updated: 2026-05-01T01:55:49Z
- Last pushed: 2025-10-28T13:13:09Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-chatbot-with-confluence-documents)
- [README](https://github.com/aws-samples/sample-chatbot-with-confluence-documents/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-chatbot-with-confluence-documents/issues)
- [Releases](https://github.com/aws-samples/sample-chatbot-with-confluence-documents/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
