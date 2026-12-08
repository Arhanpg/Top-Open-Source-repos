# aws-samples/sample-automated-systems-design-fleet-tracker

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-automated-systems-design-fleet-tracker](https://github.com/aws-samples/sample-automated-systems-design-fleet-tracker)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-automated-systems-design-fleet-tracker/blob/main/README.md)
- README blob SHA: 98bc92e772361208ea9e56e1aef173731c993f79
- README bytes captured: 13876
- README truncated at capture limit: False
- Repository ID: 1284364452
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T06:11:12+00:00

### Short excerpt (up to 300 words)

> npm install cd infra flowchart TD Device["GPS Device<br/>(per Before you begin, make

### README headings

- Fleet Tracking Platform — Implementation Guide
- Prerequisites
- Quick start
- 1. Install dependencies
- 2. Set your deployment region (defaults to us-east-1)
- 3. Bootstrap CDK (first time only)
- 4. Deploy all stacks
- Gather both IPv4 and IPv6 — clients may reach CloudFront over either, and
- IPv6 addresses rotate on macOS (privacy extensions). Either may be empty.
- 5. Provision device certificates and deploy dashboard
- 6. Start the simulator
- Table of contents
- What gets deployed
- Post-deployment access
- Email: demo@fleet-tracking.local
- Password:
- Architecture
- Dispatch system integration
- REST API
- Response (201):
- WebSocket (real-time push)
- Vehicle status lifecycle
- Monitoring and alerting
- Alarms
- Cleanup
- 1. Stop the simulator (Ctrl+C if running)
- 2. Detach IoT resources that block CDK deletion
- 3. Destroy all CDK stacks
- 4. Remove what CDK keeps (tables, stream, user pool) and orphaned resources, then
- check nothing is left. Exits 1 and lists any leftovers; a redeploy fails until they are gone.

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 1. Install dependencies

> npm install cd infra

### Architecture and design: Architecture

> flowchart TD Device["GPS Device<br/>(per

### Technology and requirements: Prerequisites

> Before you begin, make

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 536,399 |
| Shell | 34,547 |
| CSS | 3,241 |
| JavaScript | 754 |
| HTML | 480 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @types/node, esbuild, mqtt, ts-node, typescript
- dashboard/package.json (capture: captured) — dependency clues: @aws-amplify/ui-react, @aws/amazon-location-utilities-auth-helper, @smithy/signature-v4, @types/react, @types/react-dom, @vitejs/plugin-react, aws-amplify, maplibre-gl, react, react-dom, typescript, vite
- infra/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, aws-jwt-verify, constructs, esbuild, jest, ts-jest, typescript
- src/package.json (capture: captured) — dependency clues: @aws-sdk/client-apigatewaymanagementapi, @aws-sdk/client-cloudwatch, @aws-sdk/client-dynamodb, @aws-sdk/client-iot, @aws-sdk/client-iot-data-plane, @aws-sdk/client-location, @aws-sdk/client-secrets-manager, @aws-sdk/client-ses, @aws-sdk/client-sns, @aws-sdk/client-sqs, @aws-sdk/client-ssm, @aws-sdk/lib-dynamodb, @types/aws-lambda, @types/jest, @types/mqtt, @types/node, aws-jwt-verify, aws-sdk-client-mock, fast-check, jest

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-11-16T15:24:38Z
- Last pushed: 2026-12-03T00:45:08Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-automated-systems-design-fleet-tracker)
- [README](https://github.com/aws-samples/sample-automated-systems-design-fleet-tracker/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-automated-systems-design-fleet-tracker/issues)
- [Releases](https://github.com/aws-samples/sample-automated-systems-design-fleet-tracker/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
