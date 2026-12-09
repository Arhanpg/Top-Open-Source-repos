# aws-samples/sample-intelligent-rollback

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-intelligent-rollback](https://github.com/aws-samples/sample-intelligent-rollback)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-intelligent-rollback/blob/main/README.md)
- README blob SHA: 7e3693b3d96c1c325c00e2213d6d19f6276e6f88
- README bytes captured: 24861
- README truncated at capture limit: False
- Repository ID: 1355617525
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:02:03+00:00

### Short excerpt (up to 300 words)

> Run Scenario A first, See architecture/architecture.md for a An AWS account and **MCP endpoint.** API Gateway

### README headings

- Context-aware deployment rollback with AWS DevOps Agent and MCP
- Architecture
- Flow
- What needs approval
- Prerequisites
- Deployment
- Step 1: Create the generic webhook
- Step 2: Deploy the sample
- Step 3: Connect the MCP server and add the Skill
- Read-only alternative
- Usage
- Scenario A: a bad deployment (expected: ROLL BACK)
- Scenario B: a dependency outage during a good deployment (expected: HOLD)
- Inspect failed webhook deliveries
- Run the unit tests
- Configuration
- Clean up
- Security
- Production hardening
- Repository structure
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Usage

> Run Scenario A first,

### Architecture and design: Architecture

> See architecture/architecture.md for a

### Technology and requirements: Prerequisites

> An AWS account and

### Limitations and security: Security

> **MCP endpoint.** API Gateway

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 105,811 |
| Shell | 72,921 |
| Dockerfile | 2,375 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- mcp-rollback-tool/requirements.txt (capture: captured) — dependency clues: boto3, botocore
- sample-app/Dockerfile (capture: captured)
- sample-app/requirements.txt (capture: captured) — dependency clues: blinker, boto3, botocore, click, flask, gunicorn, itsdangerous, jinja2, jmespath, markupsafe, python-dateutil, s3transfer, six, urllib3, werkzeug
- webhook-forwarder/requirements.txt (capture: captured) — dependency clues: boto3, botocore

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-09-08T07:36:25Z
- Last pushed: 2026-11-17T11:25:30Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-intelligent-rollback)
- [README](https://github.com/aws-samples/sample-intelligent-rollback/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-intelligent-rollback/issues)
- [Releases](https://github.com/aws-samples/sample-intelligent-rollback/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
