# aws-samples/sample-stream-inspection-blog

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-stream-inspection-blog](https://github.com/aws-samples/sample-stream-inspection-blog)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-stream-inspection-blog/blob/main/README.md)
- README blob SHA: b83c47523c0078931f47e34948d5cc8b943af605
- README bytes captured: 4396
- README truncated at capture limit: False
- Repository ID: 1016289748
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This project demonstrates how to build a secure streaming media system on AWS using Gateway Load Balancer to inspect all video traffic without interrupting your streams. Everything is built using Infrastructure as Code (CDK) for easy deployment and management.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T07:37:47+00:00

### Short excerpt (up to 300 words)

> npm install && npm **Dual-VPC Design with Traffic AWS CLI v2 configured **Critical**: Always specify WhitelistCidr

### README headings

- Stream Intelligence Blog Project
- Architecture
- Quick Start
- Prerequisites
- Deploy
- Install and build
- Deploy with your IP whitelisted
- Test Your Deployment
- Start streaming infrastructure
- Generate test stream with playback
- Stop when done (important for cost control)
- Key Commands
- Stream Management
- Development
- Cleanup
- REQUIRED: Stop resources before destroying stack
- Destroy the stack
- Clean up any residual resources
- Stack Outputs
- Get SRT input URL for streaming
- Get HLS playback URL
- Security
- Development (your current IP only)
- Production (specific IP range)
- Project Structure
- Documentation
- Troubleshooting
- Common Issues
- Check your IP is whitelisted
- Check instance logs

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install and build

> npm install && npm

### Architecture and design: Architecture

> **Dual-VPC Design with Traffic

### Technology and requirements: Prerequisites

> AWS CLI v2 configured

### Limitations and security: Security

> **Critical**: Always specify WhitelistCidr

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 108,987 |
| JavaScript | 52,067 |
| Shell | 43,488 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-sdk/client-auto-scaling, @aws-sdk/client-cloudformation, @aws-sdk/client-cloudwatch, @aws-sdk/client-ec2, @aws-sdk/client-mediaconnect, @aws-sdk/client-medialive, @aws-sdk/client-mediapackagev2, @types/aws-lambda, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk, aws-cdk-lib, cdk-nag, constructs, eslint, jest, prettier, source-map-support
- lib/custom-resources/mediapackage-ingest-urls/lambda/package.json (capture: captured) — dependency clues: @aws-sdk/client-mediapackagev2, @types/aws-lambda, @types/node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-07-07T18:34:41Z
- Last pushed: 2025-08-06T22:28:09Z
- Topics: aws, elemental, media

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-stream-inspection-blog)
- [README](https://github.com/aws-samples/sample-stream-inspection-blog/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-stream-inspection-blog/issues)
- [Releases](https://github.com/aws-samples/sample-stream-inspection-blog/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
