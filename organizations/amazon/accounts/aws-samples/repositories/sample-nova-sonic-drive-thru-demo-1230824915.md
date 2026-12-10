# aws-samples/sample-nova-sonic-drive-thru-demo

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-nova-sonic-drive-thru-demo](https://github.com/aws-samples/sample-nova-sonic-drive-thru-demo)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-nova-sonic-drive-thru-demo/blob/main/README.md)
- README blob SHA: df6d5f092a50879ae6706e2778fe2481c69c4855
- README bytes captured: 20442
- README truncated at capture limit: False
- Repository ID: 1230824915
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:27:50+00:00

### Short excerpt (up to 300 words)

> MEMORY_ID=$(python3 -c "import json;print(json.load(open('cdk/backend-outputs.json'))['BackendStack']['MemoryId'])") The diagram is drawn Node.js 18+ Python 3.11+ See CONTRIBUTING for more

### README headings

- Drive-Thru Voice Ordering
- Demo
- Architecture
- Prerequisites
- Project Structure
- Deploy
- One command
- Step by step
- 1. Deploy backend
- 2. Generate frontend config
- 3. Build frontend
- 4. Deploy frontend
- Create a Cognito User
- How It Works
- Sample Menu
- Local Development
- Tests
- Agent (DynamoDB is mocked with moto)
- Frontend
- CDK (synthesizes both stacks; needs the frontend build above)
- Behaviour tests against the real model
- Changing the protocol
- Remembering customers
- Who the customer is
- Where each thing is kept
- How a visit uses it
- Limits and failure behaviour
- Inspecting what is remembered
- Everything Memory has about a customer: the agent's notes and the extracted records
- Their orders

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Inspecting what is remembered

> MEMORY_ID=$(python3 -c "import json;print(json.load(open('cdk/backend-outputs.json'))['BackendStack']['MemoryId'])")

### Architecture and design: Architecture

> The diagram is drawn

### Technology and requirements: Prerequisites

> Node.js 18+ Python 3.11+

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 270,723 |
| TypeScript | 109,688 |
| CSS | 7,249 |
| JavaScript | 4,581 |
| Shell | 3,269 |
| Dockerfile | 557 |
| HTML | 360 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- agent/Dockerfile (capture: captured)
- agent/requirements.txt (capture: captured) — dependency clues: aws-opentelemetry-distro, aws-sdk-bedrock-runtime, aws-sdk-signers, boto3, fastapi, hypothesis, pydantic, pytest, smithy-aws-core, smithy-aws-event-stream, smithy-core, smithy-http, smithy-json, strands-agents, uvicorn
- cdk/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, cdk-nag, constructs, pytest
- frontend/package.json (capture: captured) — dependency clues: @aws-amplify/ui-react, @eslint/js, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, aws-amplify, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, fast-check, globals, jsdom, json-schema-to-typescript, react, react-dom, tslib

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-10-01T11:59:54Z
- Last pushed: 2026-11-23T10:22:30Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-nova-sonic-drive-thru-demo)
- [README](https://github.com/aws-samples/sample-nova-sonic-drive-thru-demo/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-nova-sonic-drive-thru-demo/issues)
- [Releases](https://github.com/aws-samples/sample-nova-sonic-drive-thru-demo/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
