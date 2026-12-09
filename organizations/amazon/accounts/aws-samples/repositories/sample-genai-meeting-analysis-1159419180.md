# aws-samples/sample-genai-meeting-analysis

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-genai-meeting-analysis](https://github.com/aws-samples/sample-genai-meeting-analysis)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-genai-meeting-analysis/blob/main/README.md)
- README blob SHA: 65ae6a742b9047b54d39453fb4f2de5aa7ca09b2
- README bytes captured: 4210
- README truncated at capture limit: False
- Repository ID: 1159419180
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T15:52:03+00:00

### Short excerpt (up to 300 words)

> npm install **Frontend**: React + Vite npm install See CONTRIBUTING for more

### README headings

- Serverless Meeting Analyzer
- Architecture
- Quick Start
- 1. Deploy Infrastructure
- Install dependencies
- Build the shared dependencies
- Build the frontend
- Deploy all infrastructure
- 2. Create a Cognito User (Required for Testing)
- 3. Access Your Application
- 4. Configure Word Template
- Run Frontend Locally
- Build shared types
- Configure frontend environment with values retrieved from your cdk output or AWS console
- Edit .env.local with values from your CDK deployment outputs
- Start frontend dev server
- Sample Data
- Project Structure
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install dependencies

> npm install

### Architecture and design: Architecture

> **Frontend**: React + Vite

### Technology and requirements: Install dependencies

> npm install

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 853,373 |
| JavaScript | 3,698 |
| HTML | 413 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: typescript
- packages/frontend/package.json (capture: captured) — dependency clues: @cloudscape-design/components, @cloudscape-design/global-styles, @meeting-platform/shared, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/file-saver, @types/react, @types/react-dom, @types/react-router-dom, @vitejs/plugin-react, aws-amplify, axios, docx, fast-check, file-saver, jsdom, react, react-dom, react-markdown
- packages/infrastructure/package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock-runtime, @aws-sdk/client-dynamodb, @aws-sdk/client-lambda, @aws-sdk/client-s3, @aws-sdk/client-sfn, @aws-sdk/client-transcribe, @aws-sdk/lib-dynamodb, @aws-sdk/s3-request-presigner, @meeting-platform/shared, @types/aws-lambda, @types/jest, @types/node, aws-cdk, aws-cdk-lib, aws-sdk-client-mock, constructs, docxtemplater, dotenv, fast-check, jest
- packages/shared/package.json (capture: captured) — dependency clues: typescript
- packages/infrastructure/lambda/create-meeting/package.json (capture: captured) — dependency clues: @aws-sdk/client-dynamodb, @aws-sdk/client-s3, @aws-sdk/lib-dynamodb, @aws-sdk/s3-request-presigner, @meeting-platform/shared, @types/aws-lambda, @types/node
- packages/infrastructure/lambda/generate-analysis/package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock-runtime, @aws-sdk/client-dynamodb, @aws-sdk/lib-dynamodb, @meeting-platform/shared, @types/aws-lambda, @types/node

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-11-13T19:47:23Z
- Last pushed: 2026-03-22T07:09:34Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-genai-meeting-analysis)
- [README](https://github.com/aws-samples/sample-genai-meeting-analysis/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-genai-meeting-analysis/issues)
- [Releases](https://github.com/aws-samples/sample-genai-meeting-analysis/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
