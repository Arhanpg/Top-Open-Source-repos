# aws-samples/sample-serverless-llm-on-aws

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-serverless-llm-on-aws](https://github.com/aws-samples/sample-serverless-llm-on-aws)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-serverless-llm-on-aws/blob/main/README.md)
- README blob SHA: 96b67bb9ddde3c72e920fadcfc00d3a3931fc025
- README bytes captured: 12933
- README truncated at capture limit: False
- Repository ID: 1091998414
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Three serverless architectures for implementing real-time streaming from Large Language Models (LLMs) on AWS.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:24:48+00:00

### Short excerpt (up to 300 words)

> Each architecture is implemented 1. **Clone the repository The sample demonstrates three AWS CLI configured with

### README headings

- Serverless Strategies for Streaming LLM Responses
- Client Application
- Real-time Streaming Architectures
- 1. **Lambda Function URL with Response Streaming**
- 2. **API Gateway WebSocket API**
- 3. **AppSync with GraphQL Subscriptions and SQS**
- Implementation Overviews
- Lambda URL Streaming (`lib/lambda_url_streaming_stack.py`)
- WebSocket API (`lib/websocket_api_streaming_stack.py`)
- AppSync GraphQL with SQS (`lib/appsync_streaming_stack.py`)
- Setup and Deployment
- Prerequisites
- Quick Start
- Development Commands
- Project Structure
- Destroy Services
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Implementation Overviews

> Each architecture is implemented

### Getting started and usage: Quick Start

> 1. **Clone the repository

### Architecture and design: Real-time Streaming Architectures

> The sample demonstrates three

### Technology and requirements: Prerequisites

> AWS CLI configured with

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 98,402 |
| TypeScript | 60,416 |
| JavaScript | 10,981 |
| CSS | 6,492 |
| HTML | 366 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured)
- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, aws-cdk.aws_lambda_python_alpha, boto3, cdk-nag, constructs
- streaming-clients/package.json (capture: captured) — dependency clues: @aws-amplify/ui-react, @eslint/js, @types/react, @types/react-dom, @types/uuid, @vitejs/plugin-react, amazon-cognito-identity-js, aws-amplify, aws-sdk, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, globals, react, react-dom, react-router-dom, typescript, typescript-eslint, uuid, vite
- lambda_functions/appsync/requirements.txt (capture: captured) — dependency clues: boto3, botocore
- lambda_functions/lambda_url_streaming/package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock-runtime, aws-jwt-verify
- lambda_functions/websocket_api/requirements.txt (capture: captured) — dependency clues: PyJWT, cryptography

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-04-15T09:25:26Z
- Last pushed: 2026-01-08T23:43:48Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-serverless-llm-on-aws)
- [README](https://github.com/aws-samples/sample-serverless-llm-on-aws/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-serverless-llm-on-aws/issues)
- [Releases](https://github.com/aws-samples/sample-serverless-llm-on-aws/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
