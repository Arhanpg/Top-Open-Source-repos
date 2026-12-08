# aws-samples/sample-bda-redaction

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-bda-redaction](https://github.com/aws-samples/sample-bda-redaction)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-bda-redaction/blob/main/README.md)
- README blob SHA: 42c6bc6dc6a436cc699eaf73d305e856e907e447
- README bytes captured: 22160
- README truncated at capture limit: False
- Repository ID: 1011268508
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This repository contains a solution for Multimodal PII (Personally Identifiable Information) Redaction using Amazon Bedrock. The solution provides a workflow for detecting and redacting PII from emails and attachments using various AWS services including Amazon Bedrock Data Automation, Amazon Bedrock Guardrails, Lambda, S3, DynamoDB, and more.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T07:26:24+00:00

### Short excerpt (up to 300 words)

> This repository contains a This portal requires the The following diagram outlines This solution requires the

### README headings

- Multimodal PII Redaction Using Amazon Bedrock
- About
- Solution Architecture
- Solution Prerequisites
- Infrastructure
- CloudFormation Stacks
- Amazon SES (optional)
- Solution Deployment
- Deploy Infrastructure
- Testing
- Testing the application with Amazon SES
- Replace <<resource_name_prefix>> with resource_name_prefix used in context.json
- Testing the application without Amazon SES
- Replace <<raw_bucket>> with raw bucket name created during deployment:
- Portal
- Install Prerequisites
- Infrastructure Deployment
- Environment Variables
- Portal Deployment
- Accessing the Portal
- Access Control (optional)
- Clean up

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: About

> This repository contains a

### Getting started and usage: Install Prerequisites

> This portal requires the

### Architecture and design: Solution Architecture

> The following diagram outlines

### Technology and requirements: Solution Prerequisites

> This solution requires the

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 133,038 |
| TypeScript | 59,689 |
| Shell | 5,262 |
| SCSS | 2,268 |
| CSS | 1,767 |
| JavaScript | 734 |
| Makefile | 461 |
| HTML | 326 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- app/package.json (capture: captured) — dependency clues: @cloudscape-design/collection-hooks, @cloudscape-design/components, @cloudscape-design/design-tokens, @cloudscape-design/global-styles, @eslint/js, @hookform/resolvers, @tanstack/react-query, @tanstack/react-query-devtools, @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, axios, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, globals, moment, react, react-dom
- infra/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, aws-cdk.aws-scheduler-alpha, aws-cdk.aws-scheduler-targets-alpha, aws_lambda_powertools, boto3, botocore, cdk-nag, constructs, pyjwt, requests
- infra/pii_redaction/lambda/lambda-layer/Makefile (capture: captured)
- infra/pii_redaction/lambda/lambda-layer/requirements.txt (capture: captured) — dependency clues: cachetools, pyjwt, requests
- infra/pii_redaction/lambda/attachmentProcessing/lambda-layer/Makefile (capture: captured)
- infra/pii_redaction/lambda/attachmentProcessing/lambda-layer/requirements.txt (capture: captured) — dependency clues: Pillow, PyMuPDF, pytz

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Unknown
- Stars at capture: 6
- Forks at capture: 6
- Last updated: 2026-09-25T06:55:18Z
- Last pushed: 2026-07-28T12:09:47Z
- Topics: aws, bedrock, genai, pii, pii-detection, pii-redaction, pii-redaction-and-privacy-preservation

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-bda-redaction)
- [README](https://github.com/aws-samples/sample-bda-redaction/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-bda-redaction/issues)
- [Releases](https://github.com/aws-samples/sample-bda-redaction/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
