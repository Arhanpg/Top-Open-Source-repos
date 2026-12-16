# aws-samples/aws-websocket-async-updates

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-websocket-async-updates](https://github.com/aws-samples/aws-websocket-async-updates)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-websocket-async-updates/blob/main/README.md)
- README blob SHA: 675710f9a3f6bbd2c2bd1f8da3907ffd8d219368
- README bytes captured: 6472
- README truncated at capture limit: False
- Repository ID: 433839885
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Web clients have numerous ways of checking on the progress of an asynchronous operation: polling, long polling and websockets. This example application shows how to setup Amazon API Gateway websockets to return the results of an asynchronous Amazon Textract operation

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-16T19:01:06+00:00

### Short excerpt (up to 300 words)

> npm run install:all npm 1. The browser asks An AWS account (Create **No authentication**: this is

### README headings

- API Gateway WebSocket Example: Returning Asynchronous Results to Web Clients
- Project Structure
- How It Works
- Requirements
- Installation
- 1. Clone the Repository
- 2. Install Dependencies and Run the Tests
- 3. Deploy the Backend
- 4. Configure and Start the Frontend
- Limits
- Cleanup
- Technology Stack
- Security
- Next Steps

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 2. Install Dependencies and Run the Tests

> npm run install:all npm

### Architecture and design: How It Works

> 1. The browser asks

### Technology and requirements: Requirements

> An AWS account (Create

### Limitations and security: Security

> **No authentication**: this is

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| JavaScript | 26,442 |
| Vue | 9,903 |
| HTML | 336 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured)
- frontend/package.json (capture: captured) — dependency clues: @eslint/js, @mdi/font, @vitejs/plugin-vue, eslint, eslint-plugin-vue, globals, vite, vite-plugin-vuetify, vue, vuetify
- backend/src/s3Upload/package.json (capture: captured) — dependency clues: @aws-sdk/client-s3, @aws-sdk/s3-presigned-post
- backend/src/textract/analyze/package.json (capture: captured) — dependency clues: @aws-sdk/client-textract
- backend/src/textract/process/package.json (capture: captured) — dependency clues: @aws-sdk/client-apigatewaymanagementapi, @aws-sdk/client-dynamodb, @aws-sdk/client-textract, @aws-sdk/lib-dynamodb
- backend/src/websocket/monitor/package.json (capture: captured) — dependency clues: @aws-sdk/client-dynamodb, @aws-sdk/lib-dynamodb

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 5
- Forks at capture: 1
- Last updated: 2025-09-16T10:09:37Z
- Last pushed: 2026-12-08T19:57:08Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-websocket-async-updates)
- [README](https://github.com/aws-samples/aws-websocket-async-updates/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-websocket-async-updates/issues)
- [Releases](https://github.com/aws-samples/aws-websocket-async-updates/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
