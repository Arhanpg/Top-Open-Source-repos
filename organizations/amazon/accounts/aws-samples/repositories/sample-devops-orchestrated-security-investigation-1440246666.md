# aws-samples/sample-devops-orchestrated-security-investigation

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-devops-orchestrated-security-investigation](https://github.com/aws-samples/sample-devops-orchestrated-security-investigation)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-devops-orchestrated-security-investigation/blob/main/README.md)
- README blob SHA: cf4ea726ac49f3b8ca504c3c659e7ba275827b0e
- README bytes captured: 15549
- README truncated at capture limit: False
- Repository ID: 1440246666
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sandbox sample showing the AWS DevOps Agent investigating a live incident and delegating a differential code review to the AWS Security Agent over the Agent-to-Agent (A2A) protocol. Intentionally vulnerable; not for production.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:21:13+00:00

### Short excerpt (up to 300 words)

> The end-to-end flow, validated A disposable **sandbox** AWS An end-to-end sample where

### README headings

- DevOps-orchestrated security investigation (two managed agents, one incident)
- The story
- Architecture
- How it works
- Prerequisites
- Deploy and run
- Repository structure
- Cost
- Tear down
- Security
- Plain HTTP is for the sandbox demo only
- Responsible AI
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> The end-to-end flow, validated

### Technology and requirements: Prerequisites

> A disposable **sandbox** AWS

### Limitations and security: DevOps-orchestrated security investigation (two managed agents, one incident)

> An end-to-end sample where

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 35,632 |
| Python | 24,116 |
| Dockerfile | 1,489 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- a2a-bridge/Dockerfile (capture: captured)
- a2a-bridge/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, botocore, strands-agents
- app/Dockerfile (capture: captured)
- app/requirements.txt (capture: captured) — dependency clues: boto3, flask, gunicorn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 9
- Forks at capture: 8
- Last updated: 2026-11-18T10:43:51Z
- Last pushed: 2026-11-02T19:11:23Z
- Topics: agent-to-agent-protocol, aws, aws-bedrock-agentcore, aws-devops-agent-demo, aws-samples, aws-security-agent, cloudformation, ecs, incident-response

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-devops-orchestrated-security-investigation)
- [README](https://github.com/aws-samples/sample-devops-orchestrated-security-investigation/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-devops-orchestrated-security-investigation/issues)
- [Releases](https://github.com/aws-samples/sample-devops-orchestrated-security-investigation/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
