# aws-samples/sample-agentic-sdlc-demo1

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentic-sdlc-demo1](https://github.com/aws-samples/sample-agentic-sdlc-demo1)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentic-sdlc-demo1/blob/main/README.md)
- README blob SHA: a82465315db743ba37f41a754071c5718e66c7a7
- README bytes captured: 22614
- README truncated at capture limit: False
- Repository ID: 1427627458
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Agentic SDLC using AgentCore and React

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T15:32:22+00:00

### Short excerpt (up to 300 words)

> The full step-by-step user User interactions flow from **AWS account** with administrator

### README headings

- Agentic SDLC Transformation
- Table of contents
- Why is this relevant?
- Architecture
- Repository layout
- Prerequisites
- Quick start
- 1. Clone and install deps
- 2. Bootstrap CDK (first time per account/region)
- 3. Enable Bedrock model access in the AWS console
- (Bedrock → Model access → request "us.anthropic.claude-sonnet-4-6")
- 4. Deploy
- Optional: link an external IDE
- Account guard
- Stack outputs
- Personas and the handoff state machine
- Configured chain (BA → SA → Developer → QA → DevOps)
- Maintenance Specialist (operations dashboard)
- The Git round-trip (Developer → QA)
- Tear down
- Project structure deep dive
- Tests
- CDK assertion + account-guard tests
- Project API + post-confirm trigger + e2e (Python; requires the venv at cdk/custom-resources/.venv-project-api)
- Gateway tool Lambdas
- Runtime unit + property tests (requires a venv with strands-agents installed)
- Frontend
- Scripted BA → SA end-to-end
- Scripted full six-persona end-to-end (BA → SA → Dev → QA → DevOps, incl. Git round-trip)
- Contributing

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick start

> The full step-by-step user

### Architecture and design: Architecture

> User interactions flow from

### Technology and requirements: Prerequisites

> **AWS account** with administrator

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,006,722 |
| TypeScript | 673,459 |
| Shell | 10,157 |
| JavaScript | 7,548 |
| CSS | 5,653 |
| Dockerfile | 575 |
| HTML | 314 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: aws-cdk, aws-cdk-lib, dotenv, prettier, prettier-plugin-sh
- cdk/package.json (capture: captured) — dependency clues: @aws-cdk/aws-bedrock-agentcore-alpha, @aws-cdk/aws-bedrock-alpha, @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, fast-check, jest, source-map-support, ts-jest, ts-node, typescript, yaml
- code/ui-frontend/package.json (capture: captured) — dependency clues: @aws-sdk/client-s3, @radix-ui/react-alert-dialog, @radix-ui/react-dialog, @radix-ui/react-label, @radix-ui/react-select, @radix-ui/react-slot, @tailwindcss/typography, @tailwindcss/vite, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @vitejs/plugin-react, aws-amplify, class-variance-authority, clsx, concurrently, dompurify, fast-check, jsdom, lucide-react
- code/agentcore-gateway/lambda-diagram-tools/Dockerfile (capture: captured)
- code/agentcore-gateway/lambda-tools/requirements.txt (capture: captured) — dependency clues: pypdf, python-docx
- code/agentcore-runtime/icode-agent/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 1
- Last updated: 2026-10-20T22:54:56Z
- Last pushed: 2026-12-01T04:04:40Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentic-sdlc-demo1)
- [README](https://github.com/aws-samples/sample-agentic-sdlc-demo1/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentic-sdlc-demo1/issues)
- [Releases](https://github.com/aws-samples/sample-agentic-sdlc-demo1/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
