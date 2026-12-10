# aws-samples/sample-multi-tenant-openclaw-on-firecracker

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-multi-tenant-openclaw-on-firecracker](https://github.com/aws-samples/sample-multi-tenant-openclaw-on-firecracker)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-multi-tenant-openclaw-on-firecracker/blob/main/README.md)
- README blob SHA: 0844d92b0c7e550c70c79ef5c25df4ff48642867
- README bytes captured: 49148
- README truncated at capture limit: False
- Repository ID: 1222395717
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

🦞 OpenClaw Pool — multi-tenant AI agent platform on AWS EC2 Firecracker microVMs with per-tenant isolation, auto-scaling, and web management console.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:02:37+00:00

### Short excerpt (up to 300 words)

> uv sync Admin / User │

### README headings

- ✨ Why OpenClaw Pool?
- 📑 Table of Contents
- 🚀 Quick Start
- 1️⃣ Clone & configure
- 2️⃣ Install Python deps into .venv (CDK app.py imports aws-cdk-lib from here)
- 3️⃣ One-click CDK deploy (~5 min) — provisions VPC, ASG, ALB, Lambda, DynamoDB, AMP, Grafana, Cognito, AgentCore, KMS, WAF
- 4️⃣ Build the rootfs (~10 min, one-time, cloud-native — no local Linux required)
- 5️⃣ Create your first tenant
- 🎯 Features
- 🖥️ Web Console
- Tenants tab — Multi-host, multi-AZ live operations
- Agent Config tab — Templates, MCP tools, skills & groups
- Monitoring tab — AMP / Grafana / SNS at a glance
- Backups tab — Cross-tenant explorer with orphan support
- Logs tab — Operations audit trail (1.5.8)
- Settings tab — Infrastructure status & Fleet by AZ
- 🏗️ Architecture
- System Architecture
- Deployment Architecture
- Network Model
- Project Structure
- ⚙️ Configuration
- Config files
- Key `config.yml` knobs
- Tenant routing models
- Tear down
- 📚 API Reference
- Tenants
- Backups, Hosts, AgentCore, Audit, Skills, Templates
- Routing capacity & cutover (T3-1)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 2️⃣ Install Python deps into .venv (CDK app.py imports aws-cdk-lib from here)

> uv sync

### Architecture and design: Deployment Architecture

> Admin / User │

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,188,427 |
| Shell | 154,770 |
| HTML | 70,004 |
| JavaScript | 32,516 |
| HCL | 17,481 |
| CSS | 11,790 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: aws-cdk-lib, aws-cdk.aws-bedrock-agentcore-alpha, constructs, pyyaml
- deploy/lambda/api/requirements.txt (capture: captured) — dependency clues: PyJWT, cryptography

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 31
- Forks at capture: 4
- Last updated: 2026-10-29T01:15:53Z
- Last pushed: 2026-10-25T20:10:58Z
- Topics: ai-agents, auto-scaling, firecracker, microvm, multi-tenant, openclaw, serverless

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-multi-tenant-openclaw-on-firecracker)
- [README](https://github.com/aws-samples/sample-multi-tenant-openclaw-on-firecracker/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-multi-tenant-openclaw-on-firecracker/issues)
- [Releases](https://github.com/aws-samples/sample-multi-tenant-openclaw-on-firecracker/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
