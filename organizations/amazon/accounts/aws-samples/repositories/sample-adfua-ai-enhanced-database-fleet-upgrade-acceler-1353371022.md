# aws-samples/sample-adfua-ai-enhanced-database-fleet-upgrade-acceler

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-adfua-ai-enhanced-database-fleet-upgrade-acceler](https://github.com/aws-samples/sample-adfua-ai-enhanced-database-fleet-upgrade-acceler)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-adfua-ai-enhanced-database-fleet-upgrade-acceler/blob/main/README.md)
- README blob SHA: ec4a82ffea9f91ee28d5065c1d03fe6dd4572e58
- README bytes captured: 7422
- README truncated at capture limit: False
- Repository ID: 1353371022
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-27T10:12:25+00:00

### Short excerpt (up to 300 words)

> Select instances → **Generate

### README headings

- MySQL Upgrade Accelerator (ADFUA)
- Architecture
- Prerequisites
- Step 1 — Clone and Configure
- Step 2 — Set Up Python Environment
- Step 3 — Bootstrap CDK (one-time per account/region)
- Step 4 — Build the UI
- Zip from inside build/ so index.html is at the root
- Step 5 — Deploy All Stacks
- Step 6 — Redeploy UI with Real API URL (first time only)
- Step 7 — Enable Bedrock Model Access
- Using the Application
- 1. Prepare CSV Input
- 2. Config Generator (run once per RDS instance)
- 3. Run Pre-check
- 4. AI Summary
- 5. Upgrade (Blue/Green Deployment)
- Project Structure
- Deploying to a Different Account
- Updating After Code Changes
- Troubleshooting
- Cleanup

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: 4. AI Summary

> Select instances → **Generate

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 295,001 |
| JavaScript | 153,311 |
| Dockerfile | 4,445 |
| CSS | 2,173 |
| HTML | 508 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs
- ui_source/package.json (capture: captured) — dependency clues: @aws-sdk/client-cloudwatch-logs, @aws-sdk/client-lambda, @aws-sdk/credential-providers, @cloudscape-design/components, @cloudscape-design/global-styles, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/papaparse, amazon-cognito-identity-js, axios, cors, express, papaparse, react, react-dom, react-markdown, react-scripts, web-vitals
- docker/prechecker/Dockerfile (capture: captured)
- docker/switchover/Dockerfile (capture: captured)
- docker/upgrader/Dockerfile (capture: captured)
- lambda/test_connection/requirements.txt (capture: captured) — dependency clues: PyMySQL

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-09-01T09:29:03Z
- Last pushed: 2026-12-22T14:29:54Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-adfua-ai-enhanced-database-fleet-upgrade-acceler)
- [README](https://github.com/aws-samples/sample-adfua-ai-enhanced-database-fleet-upgrade-acceler/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-adfua-ai-enhanced-database-fleet-upgrade-acceler/issues)
- [Releases](https://github.com/aws-samples/sample-adfua-ai-enhanced-database-fleet-upgrade-acceler/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
