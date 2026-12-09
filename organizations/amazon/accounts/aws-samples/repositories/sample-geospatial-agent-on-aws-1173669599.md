# aws-samples/sample-geospatial-agent-on-aws

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-geospatial-agent-on-aws](https://github.com/aws-samples/sample-geospatial-agent-on-aws)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-geospatial-agent-on-aws/blob/main/README.md)
- README blob SHA: d488db24ab0a07f543b6fb2bec3c3a84594b617f
- README bytes captured: 11109
- README truncated at capture limit: False
- Repository ID: 1173669599
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

An AI agent that analyzes satellite imagery for any location on Earth using natural language. Ask about vegetation health, water bodies, or wildfire damage — get real results from Sentinel-2 imagery, rendered on an interactive map.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:01:16+00:00

### Short excerpt (up to 300 words)

> 1. **AWS CLI** configured

### README headings

- Geospatial Agent on AWS
- Example Queries
- Architecture
- Project Structure
- Prerequisites
- Deployment Guide
- Initial Setup (run once)
- Auto-detect your AWS account ID
- Verify
- Part 1: Deploy the Geo Agent
- Step 1: Create S3 Bucket
- Step 2: Create AgentCore Role
- Step 3: Configure Environment
- Auto-populate required values
- Step 4: Deploy Agent
- Step 5: Deploy Change Detection (optional)
- Step 6: Test Agent (optional)
- Part 2: Deploy TiTiler
- Grab TiTiler URL and API key from the stack outputs
- Part 3: Deploy React UI Frontend
- Configure
- Set your admin email (receives temporary login password)
- Auto-populate .env from shell variables
- Deploy
- Or if you use finch
- First Login
- Get your application URL
- Upload Use Case Scenarios (optional)
- Managing Users
- Monitoring

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Prerequisites

> 1. **AWS CLI** configured

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 289,467 |
| Python | 256,955 |
| Shell | 26,686 |
| Dockerfile | 10,899 |
| CSS | 3,145 |
| JavaScript | 730 |
| HTML | 648 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- frontend-cdk/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- geo_agent/Dockerfile (capture: captured)
- geo_agent/requirements.txt (capture: captured) — dependency clues: aiohappyeyeballs, aiohttp, aiosignal, anyio, autopep8, aws-opentelemetry-distro, aws-requests-auth, backoff, beautifulsoup4, bedrock-agentcore, bedrock-agentcore-starter-toolkit, boto3, botocore, chardet, dill, docstring-parser, frozenlist, googleapis-common-protos, h11, httpcore
- react-ui/Dockerfile (capture: captured)
- titiler-cdk/Dockerfile (capture: captured)
- titiler-cdk/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, constructs, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 108
- Forks at capture: 23
- Last updated: 2026-11-24T04:17:41Z
- Last pushed: 2026-11-24T18:02:14Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-geospatial-agent-on-aws)
- [README](https://github.com/aws-samples/sample-geospatial-agent-on-aws/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-geospatial-agent-on-aws/issues)
- [Releases](https://github.com/aws-samples/sample-geospatial-agent-on-aws/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
