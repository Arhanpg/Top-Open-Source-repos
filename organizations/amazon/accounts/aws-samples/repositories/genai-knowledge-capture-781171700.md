# aws-samples/genai-knowledge-capture

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/genai-knowledge-capture](https://github.com/aws-samples/genai-knowledge-capture)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/genai-knowledge-capture/blob/main/README.md)
- README blob SHA: 4b39b0bf8382bb6b5ca1758c1749a7e94a32a3b7
- README bytes captured: 12623
- README truncated at capture limit: False
- Repository ID: 781171700
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A PoC application developed using Amazon Transcribe and Amazon Bedrock to capture knowledge.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T11:24:01+00:00

### Short excerpt (up to 300 words)

> This demo application is The diagram depicts a Docker, running locally. The See CONTRIBUTING for more

### README headings

- Knowledge Capture using GenerativeAI
- Table of Contents
- Introduction
- Prerequisites
- Amazon Bedrock models
- Target technology stack
- Solution Architecture
- Deployment
- Useful CDK commands
- High-level Code Structure
- Personalizing the DocGen Application with Custom Data
- Subscribe to the Amazon SNS topic for failure notification
- Trigger the AWS StepFunction using AWS CLI
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> This demo application is

### Architecture and design: Solution Architecture

> The diagram depicts a

### Technology and requirements: Prerequisites

> Docker, running locally. The

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 82,046 |
| Dockerfile | 1,210 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, cdk-nag, constructs
- code/lambdas/generate/Dockerfile (capture: captured)
- code/lambdas/generate/requirements.txt (capture: captured) — dependency clues: aws-lambda-powertools, boto3, dominate, markdown, weasyprint
- code/lambdas/summarize/Dockerfile (capture: captured)
- code/lambdas/summarize/requirements.txt (capture: captured) — dependency clues: aws-lambda-powertools, defusedxml, langchain-aws, langchain-core, pandas
- code/lambdas/validate/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 10
- Forks at capture: 5
- Last updated: 2026-08-12T01:31:49Z
- Last pushed: 2026-09-10T23:47:33Z
- Topics: bedrock, genai, step-functions, transcribe

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/genai-knowledge-capture)
- [README](https://github.com/aws-samples/genai-knowledge-capture/blob/main/README.md)
- [Issues](https://github.com/aws-samples/genai-knowledge-capture/issues)
- [Releases](https://github.com/aws-samples/genai-knowledge-capture/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
