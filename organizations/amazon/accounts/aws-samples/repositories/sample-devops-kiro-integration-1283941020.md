# aws-samples/sample-devops-kiro-integration

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-devops-kiro-integration](https://github.com/aws-samples/sample-devops-kiro-integration)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-devops-kiro-integration/blob/main/README.md)
- README blob SHA: 642abcb4ff63ae3772668ea2ced98fc3b86a7e73
- README bytes captured: 11477
- README truncated at capture limit: False
- Repository ID: 1283941020
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:20:48+00:00

### Short excerpt (up to 300 words)

> pip3 install requests 1. Your application experiences An **AWS account** with See CONTRIBUTING for more

### README headings

- Automated Incident Remediation with AWS DevOps Agent and Kiro CLI
- Repository Structure
- Prerequisites
- Deployment
- Step 0: Set up AWS DevOps Agent
- Step 1: Deploy the sample application
- Step 2: Create the Lambda layer and deploy the event capture stack
- Step 3: Store the Kiro API key and deploy the remediation stack
- How It Works
- Testing
- Install the requests library (needed by all scripts)
- Populate test data (run from your local machine with ALB URL)
- Trigger high CPU (causes CloudWatch CPU alarm)
- Guardrails
- Cleanup
- 1. Delete the remediation stack
- 2. Delete the event capture stack
- 3. Delete the sample application stack
- 4. Delete the Kiro API key secret
- 5. Delete the Lambda layer
- Troubleshooting
- Related Resources
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install the requests library (needed by all scripts)

> pip3 install requests

### Architecture and design: How It Works

> 1. Your application experiences

### Technology and requirements: Prerequisites

> An **AWS account** with

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 62,861 |
| JavaScript | 29,994 |
| CSS | 2,192 |
| HTML | 360 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- backend/requirements.txt (capture: captured) — dependency clues: Flask, Flask-CORS, Flask-SQLAlchemy, PyJWT, PyMySQL, bcrypt, cryptography
- frontend/package.json (capture: captured) — dependency clues: @eslint/js, @types/react, @types/react-dom, @vitejs/plugin-react, axios, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, globals, react, react-dom, react-router-dom, vite

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-08-13T17:30:36Z
- Last pushed: 2026-10-03T20:03:45Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-devops-kiro-integration)
- [README](https://github.com/aws-samples/sample-devops-kiro-integration/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-devops-kiro-integration/issues)
- [Releases](https://github.com/aws-samples/sample-devops-kiro-integration/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
