# aws-samples/spark-code-interpreter

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/spark-code-interpreter](https://github.com/aws-samples/spark-code-interpreter)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/spark-code-interpreter/blob/main/README.md)
- README blob SHA: 65e3b875d8eef69041292d599d15416b79595e14
- README bytes captured: 28728
- README truncated at capture limit: False
- Repository ID: 901448143
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Text to Spark/Ray with code interpreter for AWS and 3rd party databases

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T10:39:24+00:00

### Short excerpt (up to 300 words)

> **Natural language to PySpark** **Use SoAL when:** Dataset **AWS CLI v2** configured ┌─────────────────────────────────────────────┐ │ Monitoring &

### README headings

- Project Bluebear - Spark Code Interpreter
- Architecture Overview
- Solution Flow
- Security Layers
- Key Components
- Features
- Architecture Decision: SoAL vs. EMR Serverless
- Modular MCP Tool Architecture
- Tool Split
- Call Flow
- Prerequisites
- AWS Account & Permissions
- Local Prerequisites
- AWS Region
- Getting Started
- 1. Clone and Configure
- or
- 2. Deploy Agents + Infrastructure
- 3. Start the UI
- Terminal 1: Backend
- Terminal 2: Frontend
- 4. Test
- Via test script
- Or via the UI at http://localhost:3000
- Directory Structure
- Configuration
- Workflow Example
- User Prompt
- Behind the Scenes
- Security Best Practices

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> **Natural language to PySpark**

### Architecture and design: Architecture Decision: SoAL vs. EMR Serverless

> **Use SoAL when:** Dataset

### Technology and requirements: Local Prerequisites

> **AWS CLI v2** configured

### Limitations and security: Security Layers

> ┌─────────────────────────────────────────────┐ │ Monitoring &

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 2,016,624 |
| JavaScript | 94,851 |
| Shell | 91,851 |
| Dockerfile | 9,591 |
| HTML | 1,374 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- agent-wrapper/requirements.txt (capture: captured) — dependency clues: boto3
- data-processing-agent-remove/requirements.txt (capture: captured) — dependency clues: pyyaml
- Docker/Dockerfile (capture: captured)
- Docker/requirements.txt (capture: captured) — dependency clues: boto3, kaleido, matplotlib, numpy, openpyxl, pandas, plotly, s3fs, scikit-learn, seaborn
- agent-code/code-generation-agent/Dockerfile (capture: captured)
- agent-code/code-generation-agent/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, pydantic, requests, strands-agents

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Unknown
- Stars at capture: 4
- Forks at capture: 6
- Last updated: 2026-04-28T09:39:35Z
- Last pushed: 2026-05-18T23:44:15Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/spark-code-interpreter)
- [README](https://github.com/aws-samples/spark-code-interpreter/blob/main/README.md)
- [Issues](https://github.com/aws-samples/spark-code-interpreter/issues)
- [Releases](https://github.com/aws-samples/spark-code-interpreter/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
