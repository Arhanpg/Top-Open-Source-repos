# aws-samples/sample-edge-to-cloud-digital-ops-workshop

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-edge-to-cloud-digital-ops-workshop](https://github.com/aws-samples/sample-edge-to-cloud-digital-ops-workshop)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-edge-to-cloud-digital-ops-workshop/blob/main/README.md)
- README blob SHA: 6e6034ab48fd6d1c95aaa855a43ec79dda07de68
- README bytes captured: 11660
- README truncated at capture limit: False
- Repository ID: 1273646201
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:51:13+00:00

### Short excerpt (up to 300 words)

> pnpm install **IoT Rules → AppSync AWS account with admin

### README headings

- Edge Digital Operations Workshop
- What Participants Build
- Prerequisites
- Admin Deploy (run once before Session 1)
- 1. Install dependencies
- 2. Deploy the shared platform stack + all participant slots
- Async, fire-and-forget deploy (optional)
- One-time per account: provision the orchestrator CodeBuild project.
- Trigger a deploy and get back a build-id handle (returns in seconds).
- Poll the handle to completion from your laptop.
- Smoke tests
- End-to-end tests
- Run every workshop doc against a slot (defaults to ws-e2e-test)
- Run a single doc file against a slot
- Target a specific slot explicitly
- Create a participant Cognito user
- Teardown
- Remove ONE slot: runtime cleanup, drop it from the active-slot set, then
- re-deploy the platform so CFN deletes that slot's nested stacks. Other slots
- and all shared infra (VPCs, EKS, MSK) are preserved.
- Tear down EVERYTHING (all slots + shared platform):
- Workshop Docs (Local Preview)
- One-time setup (recommended: use a virtual environment)
- Start the dev server with live reload
- Publishing to GitHub Pages
- Repository Layout
- Per-Slot Resources
- Data Pipeline
- Key Design Decisions

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 1. Install dependencies

> pnpm install

### Architecture and design: Key Design Decisions

> **IoT Rules → AppSync

### Technology and requirements: Prerequisites

> AWS account with admin

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 380,359 |
| Shell | 232,971 |
| JavaScript | 39,591 |
| Python | 23,736 |
| Go Template | 3,054 |
| CSS | 2,697 |
| Dockerfile | 1,864 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-amplify/backend, @aws-amplify/backend-cli, @types/node, aws-amplify, aws-cdk-lib, constructs, tsx, typescript
- cloud-dashboard/Dockerfile (capture: captured)
- cloud-dashboard/package.json (capture: captured) — dependency clues: @aws-crypto/sha256-js, @aws-sdk/client-athena, @aws-sdk/client-ssm, @aws-sdk/credential-provider-node, @influxdata/influxdb-client, @smithy/protocol-http, @smithy/signature-v4, @types/node, @types/pg, @types/react, @types/react-dom, @types/ws, eslint, eslint-config-next, next, pg, react, react-dom, recharts, typescript
- e2e/package.json (capture: captured) — dependency clues: @aws-sdk/client-ssm, @aws-sdk/client-sts, @types/node, playwright, tsx, typescript
- frontend/package.json (capture: captured) — dependency clues: @aws-amplify/ui-react, @aws-sdk/client-athena, @aws-sdk/client-iot, @aws-sdk/client-iot-data-plane, @types/node, @types/pg, @types/react, @types/react-dom, aws-amplify, next, pg, react, react-dom, recharts, swr, typescript
- hmi/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 2
- Last updated: 2026-09-11T03:58:48Z
- Last pushed: 2026-11-21T15:15:43Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-edge-to-cloud-digital-ops-workshop)
- [README](https://github.com/aws-samples/sample-edge-to-cloud-digital-ops-workshop/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-edge-to-cloud-digital-ops-workshop/issues)
- [Releases](https://github.com/aws-samples/sample-edge-to-cloud-digital-ops-workshop/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
