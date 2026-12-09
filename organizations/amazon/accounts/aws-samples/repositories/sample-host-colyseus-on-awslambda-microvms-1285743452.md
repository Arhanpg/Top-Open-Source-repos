# aws-samples/sample-host-colyseus-on-awslambda-microvms

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-host-colyseus-on-awslambda-microvms](https://github.com/aws-samples/sample-host-colyseus-on-awslambda-microvms)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-host-colyseus-on-awslambda-microvms/blob/main/README.md)
- README blob SHA: ff6966c685965e010164b5d4bd268703b4464e31
- README bytes captured: 8659
- README truncated at capture limit: False
- Repository ID: 1285743452
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:30:27+00:00

### Short excerpt (up to 300 words)

> npm run install:all flowchart TB subgraph browser["Player **Node.js 20+** and **npm**

### README headings

- Host a Colyseus multiplayer game server on AWS Lambda MicroVMs
- Architecture
- What runs where — the local server is NOT a game server
- Repository layout
- Prerequisites
- Quick start
- 1. Install
- 2. Run the pieces locally
- The Colyseus server on :8080 (room "game"). Useful for iterating on game logic.
- The client (Vite dev server). The game UI and single-player render offline;
- if no MicroVM is deployed yet, the connection bootstrap fails gracefully.
- 3. Deploy the server to a Lambda MicroVM
- Build the MicroVM image from server/, run an instance, write config.json.
- 4. Serve the deployed game
- 5. Inspect / tear down
- Cost model
- Production notes
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 1. Install

> npm run install:all

### Architecture and design: Architecture

> flowchart TB subgraph browser["Player

### Technology and requirements: Prerequisites

> **Node.js 20+** and **npm**

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 324,288 |
| JavaScript | 8,152 |
| Dockerfile | 1,287 |
| HTML | 607 |
| CSS | 269 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-sdk/client-lambda-microvms
- client/package.json (capture: captured) — dependency clues: @react-three/drei, @react-three/fiber, @react-three/postprocessing, @react-three/rapier, @types/node, @types/react, @types/react-dom, @types/three, @vitejs/plugin-react, colyseus.js, immer, react, react-dom, three, typescript, vite, zustand
- deploy/package.json (capture: captured) — dependency clues: @aws-sdk/client-iam, @aws-sdk/client-lambda-microvms, @aws-sdk/client-s3, @aws-sdk/client-sts, @types/node, tsx, typescript
- server/Dockerfile (capture: captured)
- server/package.json (capture: captured) — dependency clues: @colyseus/core, @colyseus/schema, @colyseus/ws-transport, @types/node, colyseus, tsx, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-07-06T00:42:21Z
- Last pushed: 2026-10-21T14:39:07Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-host-colyseus-on-awslambda-microvms)
- [README](https://github.com/aws-samples/sample-host-colyseus-on-awslambda-microvms/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-host-colyseus-on-awslambda-microvms/issues)
- [Releases](https://github.com/aws-samples/sample-host-colyseus-on-awslambda-microvms/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
