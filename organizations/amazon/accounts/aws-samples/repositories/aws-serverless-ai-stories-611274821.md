# aws-samples/aws-serverless-ai-stories

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-serverless-ai-stories](https://github.com/aws-samples/aws-serverless-ai-stories)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-serverless-ai-stories/blob/main/README.md)
- README blob SHA: 8e6584d605ec6054c9efe1d0fc3fc2eb8d0ffece
- README bytes captured: 6246
- README truncated at capture limit: False
- Repository ID: 611274821
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Example open source event-driven application that generates a new bed time story for your children every night using Lambda, EventBridge, DynamoDB, App Runner, ChatGPT and DALL-E.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-03T12:52:39+00:00

### Short excerpt (up to 300 words)

> ⏱️ EventBridge Scheduler to 1. Every day at OpenAI API Key Node See CONTRIBUTING for more

### README headings

- Core Features
- How it works
- Design choices
- Hosting the frontend application
- EventBridge Pub/Sub
- Three DynamoDB tables vs one
- Deploying
- Prerequisites
- Create your OpenAI API Key and add to Secret Manager.
- Deploy into your AWS account
- Generating a story
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Core Features

> ⏱️ EventBridge Scheduler to

### Architecture and design: How it works

> 1. Every day at

### Technology and requirements: Prerequisites

> OpenAI API Key Node

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 33,776 |
| JavaScript | 2,650 |
| Dockerfile | 1,370 |
| CSS | 61 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured)
- backend/package.json (capture: captured) — dependency clues: @aws-cdk/aws-amplify, @aws-cdk/aws-amplify-alpha, @aws-cdk/aws-apprunner, @aws-sdk/client-dynamodb, @aws-sdk/util-dynamodb, @types/jest, @types/node, @types/uuid, aws-cdk, aws-cdk-lib, constructs, jest, openai, source-map-support, ts-jest, ts-node, typescript, uuid
- frontend/Dockerfile (capture: captured)
- frontend/package.json (capture: captured) — dependency clues: @aws-sdk/client-dynamodb, @aws-sdk/util-dynamodb, @headlessui/react, @heroicons/react, @tailwindcss/typography, @types/node, @types/react, @types/react-dom, autoprefixer, next, postcss, react, react-dom, tailwindcss, typescript
- backend/src/create-story/package.json (capture: captured) — dependency clues: @aws-sdk/client-dynamodb, @aws-sdk/client-secrets-manager, @aws-sdk/util-dynamodb, @types/aws-lambda, openai
- backend/src/generate-audio-for-story/package.json (capture: captured) — dependency clues: @aws-sdk/client-dynamodb, @aws-sdk/client-polly, @aws-sdk/client-s3, @aws-sdk/s3-request-presigner, @aws-sdk/util-dynamodb, @types/aws-lambda

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 150
- Forks at capture: 45
- Last updated: 2026-11-15T19:35:01Z
- Last pushed: 2024-03-22T14:33:58Z
- Topics: chatgpt, dalle, dynamodb, event-driven-architecture, eventbridge, serverless

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-serverless-ai-stories)
- [README](https://github.com/aws-samples/aws-serverless-ai-stories/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-serverless-ai-stories/issues)
- [Releases](https://github.com/aws-samples/aws-serverless-ai-stories/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
