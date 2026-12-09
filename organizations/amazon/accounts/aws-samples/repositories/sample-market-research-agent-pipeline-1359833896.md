# aws-samples/sample-market-research-agent-pipeline

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-market-research-agent-pipeline](https://github.com/aws-samples/sample-market-research-agent-pipeline)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-market-research-agent-pipeline/blob/main/README.md)
- README blob SHA: 4d0e295b124c74e56d7a4d1e0260707c306e42ba
- README bytes captured: 18270
- README truncated at capture limit: False
- Repository ID: 1359833896
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T18:09:16+00:00

### Short excerpt (up to 300 words)

> The AI pipeline runs **AWS CLI** v2.x configured

### README headings

- Market Research Intelligence Platform
- Disclaimer
- Prerequisites
- Configuration Files
- 1. `backend/config.json` — Backend Infrastructure Config
- 2. `frontend/cdk/config.json` — Frontend Infrastructure Config
- 3. `frontend/newsletter-app/.env` — Frontend Runtime Config
- 4. `backend/domain_profiles/market_research.json` — Domain Profile
- 5. `backend/domain_profiles/scraper_domains.json` — Scraper Config
- Deployment Steps
- 1. Create Secrets Manager Secret
- 2. Deploy Backend CDK Stack
- 3. Upload Configuration Files to S3
- 4. Sync Knowledge Bases
- 5. Deploy Frontend CDK Stack
- 6. Configure and Deploy Frontend App
- 7. Create a Cognito User
- 8. Verify
- Accessing the Application
- User Guide: Generating Intelligence Briefs
- Viewing Outputs & Regenerating Insights
- Administration & Configuration
- Managing Client Data & Historical Knowledge
- Configuring Search Domains
- Backend Capabilities (config.json)
- Agent Architecture
- Data Ingestion Pipeline
- Knowledge Bases
- Domain Profile Configuration

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Agent Architecture

> The AI pipeline runs

### Technology and requirements: Prerequisites

> **AWS CLI** v2.x configured

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 230,261 |
| TypeScript | 148,429 |
| Dockerfile | 6,558 |
| JavaScript | 2,072 |
| Batchfile | 2,030 |
| CSS | 1,891 |
| Shell | 1,403 |
| HTML | 376 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- backend/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, aws-cdk.aws-bedrock-agentcore-alpha, cdk-nag, constructs
- backend/agent-code/Dockerfile (capture: captured)
- backend/agent-code/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, pydantic, strands-agents
- frontend/cdk/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, cdk-nag, constructs
- frontend/newsletter-app/package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock-agent-runtime, @aws-sdk/client-s3, @aws-sdk/credential-providers, @eslint/js, @types/react, @types/react-dom, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vitejs/plugin-react, amazon-cognito-identity-js, autoprefixer, aws-amplify, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, postcss, process, react, react-dom, stream-browserify
- backend/market_research_intelligence/lambdas/api_connector_lambda/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-09-15T08:01:07Z
- Last pushed: 2026-10-29T09:26:16Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-market-research-agent-pipeline)
- [README](https://github.com/aws-samples/sample-market-research-agent-pipeline/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-market-research-agent-pipeline/issues)
- [Releases](https://github.com/aws-samples/sample-market-research-agent-pipeline/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
