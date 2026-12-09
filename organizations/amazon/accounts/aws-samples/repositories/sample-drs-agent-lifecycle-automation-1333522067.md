# aws-samples/sample-drs-agent-lifecycle-automation

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-drs-agent-lifecycle-automation](https://github.com/aws-samples/sample-drs-agent-lifecycle-automation)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-drs-agent-lifecycle-automation/blob/main/README.md)
- README blob SHA: bea1908004bff5ab82a859babc06f7b758426376
- README bytes captured: 14498
- README truncated at capture limit: False
- Repository ID: 1333522067
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:32:48+00:00

### Short excerpt (up to 300 words)

> **Tag-driven lifecycle** — DR=yes This sample demonstrates how ┌─────────────────────────────────────────────────────────────────────────┐ │ SOURCE REGION An AWS account with The IAM role follows

### README headings

- Automate the Full AWS DRS Agent Lifecycle: Install, Heal, Offboard
- Architecture
- Features
- Prerequisites
- Repository Structure
- Deployment
- Step 1: Configure
- Edit config.yaml with your AWS account ID, regions, and preferences
- Step 2: Deploy (automated)
- Step 2a: Deploy IAM Role
- Step 2b: Register SSM Documents
- Step 2c: Deploy EventBridge Rules
- Source region rules (tag change + heal receive)
- DR region rule (stalled event forwarding)
- Step 2d: Deploy State Manager Association
- Step 2e: Initialize Parameter Store
- Configuration
- Usage
- Onboard an Instance
- Offboard an Instance
- Pause Automation (DR Event Stand-Down)
- Activate stand-down
- Deactivate stand-down (resume normal operations)
- Monitor
- Cleanup
- Delete CloudFormation stacks
- Delete SSM documents
- Delete Parameter Store entry
- Security
- Cost

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> **Tag-driven lifecycle** — DR=yes

### Getting started and usage: Automate the Full AWS DRS Agent Lifecycle: Install, Heal, Offboard

> This sample demonstrates how

### Architecture and design: Architecture

> ┌─────────────────────────────────────────────────────────────────────────┐ │ SOURCE REGION

### Technology and requirements: Prerequisites

> An AWS account with

### Limitations and security: Security

> The IAM role follows

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 16,397 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-09-28T17:24:19Z
- Last pushed: 2026-09-28T17:22:46Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-drs-agent-lifecycle-automation)
- [README](https://github.com/aws-samples/sample-drs-agent-lifecycle-automation/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-drs-agent-lifecycle-automation/issues)
- [Releases](https://github.com/aws-samples/sample-drs-agent-lifecycle-automation/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
