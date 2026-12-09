# aws-samples/sample-efficiency-analytics-assistant-for-kiro

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-efficiency-analytics-assistant-for-kiro](https://github.com/aws-samples/sample-efficiency-analytics-assistant-for-kiro)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-efficiency-analytics-assistant-for-kiro/blob/main/README.md)
- README blob SHA: 3f4a1aa8dc28fb5e0762a6db51e0da9d2f03d18c
- README bytes captured: 18809
- README truncated at capture limit: False
- Repository ID: 1442721080
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A self-hosted analytics dashboard for tracking AI coding assistant usage across an organization, built on Athena, Lambda, and React. Includes natural-language Q&A, model-concentration analysis, and monthly tier suggestions. Serverless, deploys to your own AWS account. Sample code only, not production-ready.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:51:37+00:00

### Short excerpt (up to 300 words)

> **KPI overview**: registered / See the architecture diagram **Node.js 20 or later** **Authentication**: Amazon Cognito Hosted

### README headings

- Efficiency Analytics Assistant for Kiro
- 1. Features (for end users)
- 1.1 Usage dashboard
- 1.2 Model concentration analysis
- 1.3 Natural-language Q&A
- 1.4 Monthly usage report (tier suggestions + suggested shutdown + automated email)
- 1.5 Admin center (multiplier maintenance)
- 2. Deployment guide (for deployers)
- 2.1 Prerequisites
- Minimum IAM permissions for deployment
- 2.2 Python environment
- Optional (run backend unit tests locally):
- 2.3 Fill in deployment parameters
- 2.4 Bootstrap (once per account+region)
- 2.5 Deploy Data / Auth / Api
- 2.6 First Web deploy (to get the CloudFront domain)
- 2.7 Back-fill callbacks/CORS and redeploy
- 2.8 Initialize data (real mode)
- Sync the roster/departments into DynamoDB
- Back-fill historical CSV → Parquet
- 2.9 Create a dashboard user and sign in
- 2.10 (Optional) Deploy the NL Q&A Agent
- Cost note
- Architecture
- 3. Dashboard users
- 4. Security
- 5. Local development
- Backend unit tests
- Frontend local dev (reads public/config.json in the same dir, can point at a deployed API/Cognito)
- 6. Metric notes (data accuracy)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 1.1 Usage dashboard

> **KPI overview**: registered /

### Architecture and design: Architecture

> See the architecture diagram

### Technology and requirements: 2.1 Prerequisites

> **Node.js 20 or later**

### Limitations and security: 4. Security

> **Authentication**: Amazon Cognito Hosted

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 274,663 |
| TypeScript | 118,394 |
| Dockerfile | 1,323 |
| HTML | 325 |
| CSS | 250 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- frontend/package.json (capture: captured) — dependency clues: @ant-design/icons, @types/react, @types/react-dom, @vitejs/plugin-react, antd, dayjs, echarts, echarts-for-react, react, react-dom, react-router-dom, typescript, vite
- infra/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs
- backend/agent/Dockerfile (capture: captured)
- backend/agent/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, strands-agents

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-02T09:09:56Z
- Last pushed: 2026-11-14T06:04:51Z
- Topics: athena, aws, aws-cdk, dashboard, kiro, lambda, react, sample-code

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-efficiency-analytics-assistant-for-kiro)
- [README](https://github.com/aws-samples/sample-efficiency-analytics-assistant-for-kiro/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-efficiency-analytics-assistant-for-kiro/issues)
- [Releases](https://github.com/aws-samples/sample-efficiency-analytics-assistant-for-kiro/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
