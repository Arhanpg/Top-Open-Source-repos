# aws-samples/aws-websocket-async-updates

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-websocket-async-updates](https://github.com/aws-samples/aws-websocket-async-updates)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-websocket-async-updates/blob/main/README.md)
- README blob SHA: 0935cf01e4253decc8d44cb7cac6e5bd7db86e06
- README bytes captured: 3386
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
- Captured: 2026-12-04T09:03:21+00:00

### Short excerpt (up to 300 words)

> Updated to latest secure 1. Fork this repo An AWS account. (Create Updated to latest secure

### README headings

- API Gateway WebSocket Example: Returning Asynchronous Results to Web Clients
- Requirements
- Backend Installation Instructions
- Frontend Installation Instructions
- Cleanup
- Technology Stack
- Security Features
- Next Steps

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Security Features

> Updated to latest secure

### Getting started and usage: Backend Installation Instructions

> 1. Fork this repo

### Technology and requirements: Requirements

> An AWS account. (Create

### Limitations and security: Security Features

> Updated to latest secure

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| JavaScript | 11,116 |
| Vue | 7,796 |
| HTML | 1,254 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- frontend/package.json (capture: captured) — dependency clues: @babel/eslint-parser, @eslint/js, @mdi/font, @vitejs/plugin-vue, axios, eslint, eslint-plugin-vue, sass, vite, vite-plugin-vuetify, vue, vue-router, vuetify
- backend/src/s3Upload/package.json (capture: captured) — dependency clues: @aws-sdk/client-s3, @aws-sdk/s3-request-presigner
- backend/src/textract/analyze/package.json (capture: captured) — dependency clues: @aws-sdk/client-textract
- backend/src/textract/process/package.json (capture: captured) — dependency clues: @aws-sdk/client-apigatewaymanagementapi, @aws-sdk/client-dynamodb, @aws-sdk/client-textract, @aws-sdk/lib-dynamodb
- backend/src/websocket/monitor/package.json (capture: captured) — dependency clues: @aws-sdk/client-dynamodb, @aws-sdk/lib-dynamodb
- backend/src/websocket/onconnect/package.json (capture: captured) — dependency clues: @aws-sdk/client-dynamodb, @aws-sdk/lib-dynamodb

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
- Last pushed: 2025-09-16T10:09:33Z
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
