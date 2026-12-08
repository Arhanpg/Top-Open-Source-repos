# aws-samples/sample-amazon-nova-sonic-chat-companion

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-amazon-nova-sonic-chat-companion](https://github.com/aws-samples/sample-amazon-nova-sonic-chat-companion)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-amazon-nova-sonic-chat-companion/blob/main/README.md)
- README blob SHA: 8fea5516407c4b726e3151c12fcd11ad55a484ec
- README bytes captured: 20384
- README truncated at capture limit: False
- Repository ID: 1032418867
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample application demonstrating how to create a speech-to-speech WPA application using Amazon Nova Sonic providing multilingual chat, conversation recording and tools

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T05:15:10+00:00

### Short excerpt (up to 300 words)

> 1. Clone the repository Node.js 18 or later Client secrets are encrypted

### README headings

- Amazon Nova Sonic Chat: A Real-Time Voice Chat Application with Amazon Bedrock Integration
- Repository Structure
- Usage Instructions
- Prerequisites
- Installation
- API configuration
- CDK deployment
- Configure users
- Accessing the application
- Using the application
- Native app (macOS and iOS)
- Local development
- Web Search Tool Configuration
- Defining New Tools
- Tool Structure
- Using MCP (Model Context Protocol) Tools
- Accessing MCP Tool Management
- Adding a New MCP Tool
- Managing Your Tools
- Using Tools in Conversations
- Tool Security
- Troubleshooting
- Infrastructure
- Deployment
- Deploy on Amazon Bedrock AgentCore Runtime
- Copy the API keys from packages/api/.env into the stack's secret (values aren't printed):
- NOTES on iOS
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Installation

> 1. Clone the repository

### Technology and requirements: Prerequisites

> Node.js 18 or later

### Limitations and security: Tool Security

> Client secrets are encrypted

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 389,217 |
| Swift | 141,303 |
| JavaScript | 21,253 |
| CSS | 5,856 |
| HTML | 3,461 |
| Shell | 2,033 |
| Dockerfile | 614 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @smithy/core, prettier, turbo
- packages/api/Dockerfile (capture: captured)
- packages/api/package.json (capture: captured) — dependency clues: @aws-lambda-powertools/logger, @aws-sdk/client-bedrock-runtime, @aws-sdk/client-cloudwatch, @aws-sdk/client-secrets-manager, @aws-sdk/client-ssm, @aws-sdk/credential-providers, @smithy/node-http-handler, @smithy/types, @types/aws-lambda, @types/express, @types/fs-extra, @types/jsdom, @types/node, @types/ws, @types/xml2js, dotenv, eslint, express, fs-extra, jsdom
- packages/cdk/package.json (capture: captured) — dependency clues: @nova-s2s/api, @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk, cdk-nag, constructs, dotenv, esbuild, jest, source-map-support, ts-jest, ts-node, typescript
- packages/web/package.json (capture: captured) — dependency clues: @nova-s2s/api, @radix-ui/react-avatar, @radix-ui/react-dialog, @radix-ui/react-label, @radix-ui/react-radio-group, @radix-ui/react-scroll-area, @radix-ui/react-select, @radix-ui/react-slot, @radix-ui/react-switch, @radix-ui/react-toast, @smithy/node-http-handler, @smithy/types, @types/node, @types/react, @types/react-dom, @types/uuid, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vitejs/plugin-react, autoprefixer
- packages/cdk/docker/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 13
- Forks at capture: 2
- Last updated: 2026-10-16T12:39:22Z
- Last pushed: 2026-11-30T11:27:18Z
- Topics: amazon-nova, amazon-nova-sonic, aws, serverless, speech-to-speech

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-amazon-nova-sonic-chat-companion)
- [README](https://github.com/aws-samples/sample-amazon-nova-sonic-chat-companion/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-amazon-nova-sonic-chat-companion/issues)
- [Releases](https://github.com/aws-samples/sample-amazon-nova-sonic-chat-companion/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
