# aws-samples/sample-web-application-host

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-web-application-host](https://github.com/aws-samples/sample-web-application-host)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-web-application-host/blob/main/README.md)
- README blob SHA: 9b526c633ef474543274184508db7c7e813ca4b1
- README bytes captured: 22890
- README truncated at capture limit: False
- Repository ID: 1250822432
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T08:39:13+00:00

### Short excerpt (up to 300 words)

> ✅ **Dynamic Routing**: Route sudo dnf update -y User Request (api.example.com) ↓ sudo dnf update -y ✅ Use HTTPS only

### README headings

- Sample Web Application Host
- 🏗️ Architecture
- Application Hosting Model — Lambda + Lambda Web Adapter (LWA)
- ✨ Features
- 📁 Project Structure
- 🚀 Deployment Walkthrough (EC2 / Amazon Linux 2023)
- Step 0 — Provision the EC2 deployment host
- Step 1 — Install prerequisites on the EC2 host
- Git, Python 3.11, build tools
- Node.js 20 (for CDK CLI)
- AWS CDK CLI
- Docker (for the demo backend image)
- Sanity check
- Step 2 — Issue an ACM certificate (us-east-1)
- Step 3 — Clone and configure
- Step 4 — Bootstrap and deploy the CDK stack
- First time only in this account/region
- Synth as a dry-run check before paying for resources
- Deploy
- Step 5 — Build and push the demo backend image (on the same EC2)
- Provision an ECR repo (one-time)
- Authenticate Docker to ECR
- Build and push
- Step 6 — Deploy the demo Lambda + register the subdomain
- Step 7 — Configure your wildcard DNS
- Step 8 — Verify routing end-to-end
- 📖 Usage Examples
- Add Subdomain Mapping
- Map 'app' subdomain to Lambda Function URL
- Map 'api' subdomain to API Gateway

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: ✨ Features

> ✅ **Dynamic Routing**: Route

### Getting started and usage: Step 1 — Install prerequisites on the EC2 host

> sudo dnf update -y

### Architecture and design: 🏗️ Architecture

> User Request (api.example.com) ↓

### Technology and requirements: Step 1 — Install prerequisites on the EC2 host

> sudo dnf update -y

### Limitations and security: 🔒 Security Best Practices

> ✅ Use HTTPS only

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 25,099 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- infrastructure/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs
- examples/expressjs-demo/app/Dockerfile (capture: captured)
- examples/expressjs-demo/app/src/package.json (capture: captured) — dependency clues: express

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-07-21T09:10:17Z
- Last pushed: 2026-10-17T04:16:33Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-web-application-host)
- [README](https://github.com/aws-samples/sample-web-application-host/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-web-application-host/issues)
- [Releases](https://github.com/aws-samples/sample-web-application-host/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
