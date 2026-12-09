# aws-samples/sample-elasticache-operations-review

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-elasticache-operations-review](https://github.com/aws-samples/sample-elasticache-operations-review)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-elasticache-operations-review/blob/main/README.md)
- README blob SHA: ee094962faac63a21fe31afc845c010a4c62989f
- README bytes captured: 20733
- README truncated at capture limit: False
- Repository ID: 1350694328
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

 An AI agent skill that reviews an Amazon ElastiCache fleet against AWS Well-Architected best practices. Read-only Python scripts collect CloudWatch metrics and run configuration checks; an AI agent interprets, prioritizes, estimates savings, and generates a report.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T00:12:48+00:00

### Short excerpt (up to 300 words)

> **Security & reliability posture** **Claude Code** discovers skills Three layers cooperate — **AWS Agent Toolkit — This is a local,

### README headings

- Amazon ElastiCache Operations Review — AI Agent Skill for AWS Well-Architected Reviews
- What it does
- Prerequisites
- Architecture
- How It Works
- Usage
- With AI Agent (Primary)
- Installing the skill (so your agent discovers it)
- Personal (available everywhere) — run from the repo root:
- — or project-scoped, so only one project loads it:
- Global (available in every workspace) — run from the repo root:
- — or workspace-scoped, from your project root:
- Standalone CLI (Data Collection Only)
- Run the collection pipeline (Stages 1-3.5)
- Writes inventory.json, metrics.json, analysis.json, config_findings.json to ./output/
- The agent reads these to produce the assessment.
- Try it without an AWS account
- What Scripts Produce (Data)
- What the Agent Produces (Judgment)
- Required IAM Permissions
- Security & Data Handling
- Project Structure
- FAQ
- Does it modify my ElastiCache clusters?
- Which engines and deployment types are supported?
- Can I try it without an AWS account?
- Which AI agents can run it?
- Do I need the AWS Agent Toolkit?
- Is the analysis reproducible?
- How much does it cost to run?

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: What it does

> **Security & reliability posture**

### Getting started and usage: Installing the skill (so your agent discovers it)

> **Claude Code** discovers skills

### Architecture and design: Architecture

> Three layers cooperate —

### Technology and requirements: Prerequisites

> **AWS Agent Toolkit —

### Limitations and security: Security & Data Handling

> This is a local,

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,264,351 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- requirements.txt (capture: captured) — dependency clues: boto3, numpy

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-09-25T05:12:11Z
- Last pushed: 2026-09-15T06:47:35Z
- Topics: agent-skill, ai-review, aws, claude-code, claude-skills, cost-optimization, devops, elasticache, elasticache-redis, python, redis, resilience, rightsizing, security, sre, valkey, well-architected

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-elasticache-operations-review)
- [README](https://github.com/aws-samples/sample-elasticache-operations-review/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-elasticache-operations-review/issues)
- [Releases](https://github.com/aws-samples/sample-elasticache-operations-review/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
