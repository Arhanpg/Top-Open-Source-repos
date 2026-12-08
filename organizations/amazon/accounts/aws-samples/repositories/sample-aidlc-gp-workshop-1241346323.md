# aws-samples/sample-aidlc-gp-workshop

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-aidlc-gp-workshop](https://github.com/aws-samples/sample-aidlc-gp-workshop)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-aidlc-gp-workshop/blob/main/README.md)
- README blob SHA: 4fe4c964e811e11611e096bdc9ce7dea5a441741
- README bytes captured: 6634
- README truncated at capture limit: False
- Repository ID: 1241346323
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T04:20:04+00:00

### Short excerpt (up to 300 words)

> See docs/ARCHITECTURE.md for the AWS account with **Bedrock

### README headings

- AI Innovation Grand Prix: AWS Sample Workshop
- What Participants Learn
- How the Game Works
- Prerequisites
- Quick Start
- 1. Bootstrap CDK in both regions (first deploy only).
- Main stack lives in us-west-2, WAF stack in us-east-1.
- 2. One-shot deploy: agents + CDK infra + Lambdas + frontend, seed teams,
- create the admin user (used to control the game during a session)
- Running a Workshop Session
- Updating After a Deploy
- Redeploy everything (infra + lambdas + frontend)
- Agents only (rebuilds all 3 AgentCore runtimes, syncs ARNs to Lambdas + IAM)
- Uninstalling
- Destroy AgentCore runtimes + CDK stacks + S3 frontend bucket
- Repository Structure
- Architecture
- Facilitator Guide
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> See docs/ARCHITECTURE.md for the

### Technology and requirements: Prerequisites

> AWS account with **Bedrock

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 641,425 |
| TypeScript | 286,942 |
| CSS | 97,120 |
| Shell | 66,188 |
| JavaScript | 60,022 |
| Dockerfile | 1,387 |
| HTML | 365 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- frontend/package.json (capture: captured) — dependency clues: @aws-sdk/client-cognito-identity, @eslint/js, @playwright/test, @testing-library/jest-dom, @testing-library/react, @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, aws4fetch, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, globals, i18next, jsdom, react, react-dom, react-i18next, react-markdown
- infra/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs
- agents/build-insights/Dockerfile (capture: captured)
- agents/build-insights/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, pyyaml, strands-agents
- agents/design-lead/Dockerfile (capture: captured)
- agents/design-lead/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, pyyaml, strands-agents

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 0
- Last updated: 2026-10-14T06:05:36Z
- Last pushed: 2026-08-11T23:52:32Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-aidlc-gp-workshop)
- [README](https://github.com/aws-samples/sample-aidlc-gp-workshop/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-aidlc-gp-workshop/issues)
- [Releases](https://github.com/aws-samples/sample-aidlc-gp-workshop/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
