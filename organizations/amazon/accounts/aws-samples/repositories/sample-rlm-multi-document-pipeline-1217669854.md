# aws-samples/sample-rlm-multi-document-pipeline

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-rlm-multi-document-pipeline](https://github.com/aws-samples/sample-rlm-multi-document-pipeline)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-rlm-multi-document-pipeline/blob/main/README.md)
- README blob SHA: f7dca75819e8c66ec40474bb90bf002bb317febb
- README bytes captured: 36432
- README truncated at capture limit: False
- Repository ID: 1217669854
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T11:24:48+00:00

### Short excerpt (up to 300 words)

> git clone <repository-url> cd ┌─────────────────────────────────────────────────────────────────────┐ │ Document Ingestion AWS account with permission **REPL sandboxing:** AST-based validation

### README headings

- RLM-Powered Multi-Document Reasoning Pipeline on AWS
- Architecture
- AWS Services Used
- Why a single Standard workflow for both the recursive loop and sub-LM dispatch?
- Prerequisites
- Project Structure
- Deployment
- 1. Clone and install dependencies
- 2. Build the REPL Lambda Layer
- 3. (Optional) Review Bedrock model permissions
- 4. Deploy
- 5. (Optional) Configure Bedrock Guardrails
- Usage
- Single Document
- Multi-Document Batch
- Upload corpus documents first (any prefix outside incoming/ works)
- Trigger the pipeline with the manifest
- Direct Mode (bypass the RLM loop)
- Output
- Configuration
- Prompt engineering
- Root LM prompt — the 8 critical rules
- Sub-LM prompt
- Direct mode prompt
- Customizing for your domain
- Testing
- Install development dependencies
- Run unit tests
- Run integration tests
- Run load tests

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 1. Clone and install dependencies

> git clone <repository-url> cd

### Architecture and design: Architecture

> ┌─────────────────────────────────────────────────────────────────────┐ │ Document Ingestion

### Technology and requirements: Prerequisites

> AWS account with permission

### Limitations and security: Security

> **REPL sandboxing:** AST-based validation

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 170,686 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs
- lambda/repl_execution/requirements.txt (capture: captured) — dependency clues: pandas

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-05-22T05:35:22Z
- Last pushed: 2026-05-07T08:03:41Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-rlm-multi-document-pipeline)
- [README](https://github.com/aws-samples/sample-rlm-multi-document-pipeline/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-rlm-multi-document-pipeline/issues)
- [Releases](https://github.com/aws-samples/sample-rlm-multi-document-pipeline/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
