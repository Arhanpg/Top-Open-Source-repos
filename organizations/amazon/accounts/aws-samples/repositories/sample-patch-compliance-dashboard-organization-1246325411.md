# aws-samples/sample-patch-compliance-dashboard-organization

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-patch-compliance-dashboard-organization](https://github.com/aws-samples/sample-patch-compliance-dashboard-organization)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-patch-compliance-dashboard-organization/blob/main/README.md)
- README blob SHA: 66ea4d2f707e8dff36db943df6fa8fc640cdefae
- README bytes captured: 20010
- README truncated at capture limit: False
- Repository ID: 1246325411
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A serverless dashboard for visualizing patch compliance across multiple AWS accounts and regions. Built on AWS Systems Manager Resource Data Sync data, it provides a centralized view of patch status for thousands of EC2 instances.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:03:02+00:00

### Short excerpt (up to 300 words)

> The existing Resource Data **Multi-Account Overview**: Aggregate compliance For a full architecture Before you deploy, make For a complete description

### README headings

- Multi-Account Patch Compliance Dashboard
- Overview:
- Per account details :
- Contents
- Prerequisites
- Using a specific AWS profile
- Deployment
- Deploy the dashboard
- Example
- Accessing the Dashboard
- Prerequisites for an operator
- Two ways to connect
- Open the dashboard
- Audit trail
- Closing a session
- TLS certificates
- Refreshing the cache manually
- Replace patch-dashboard with your stack name
- When to use it
- Watching it complete
- In another terminal, check the cache file LastModified
- Features
- Architecture
- How it works
- Tech Stack
- Project Structure
- API Endpoints
- Cache Format
- Small Accounts (≤500 instances)
- Large Accounts (>500 instances)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: What is **not** covered

> The existing Resource Data

### Features and capabilities: Features

> **Multi-Account Overview**: Aggregate compliance

### Architecture and design: Architecture

> For a full architecture

### Technology and requirements: Prerequisites

> Before you deploy, make

### Limitations and security: Security

> For a complete description

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| JavaScript | 444,783 |
| Python | 148,292 |
| Shell | 38,133 |
| CSS | 3,101 |
| HTML | 360 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- frontend/package.json (capture: captured) — dependency clues: @cloudscape-design/components, @cloudscape-design/global-styles, @eslint/js, @testing-library/jest-dom, @testing-library/react, @types/react, @types/react-dom, @vitejs/plugin-react, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, fast-check, globals, jsdom, react, react-dom, react-router-dom, vite, vitest
- lambda/api/requirements.txt (capture: captured) — dependency clues: boto3, hypothesis, pytest, pytest-cov
- lambda/cache/requirements.txt (capture: captured) — dependency clues: boto3, hypothesis, pytest, pytest-cov
- lambda/frontend/requirements.txt (capture: captured) — dependency clues: boto3, hypothesis, pytest, pytest-cov
- lambda/shared/requirements.txt (capture: captured) — dependency clues: boto3, hypothesis, pytest, pytest-cov

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-06-29T01:59:34Z
- Last pushed: 2026-08-12T04:47:51Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-patch-compliance-dashboard-organization)
- [README](https://github.com/aws-samples/sample-patch-compliance-dashboard-organization/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-patch-compliance-dashboard-organization/issues)
- [Releases](https://github.com/aws-samples/sample-patch-compliance-dashboard-organization/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
