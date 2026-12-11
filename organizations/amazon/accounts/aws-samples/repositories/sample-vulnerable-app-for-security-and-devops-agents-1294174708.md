# aws-samples/sample-vulnerable-app-for-security-and-devops-agents

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-vulnerable-app-for-security-and-devops-agents](https://github.com/aws-samples/sample-vulnerable-app-for-security-and-devops-agents)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-vulnerable-app-for-security-and-devops-agents/blob/main/README.md)
- README blob SHA: 91cdc05b26112f2713e29e655b56362d79b9cc18
- README bytes captured: 9821
- README truncated at capture limit: False
- Repository ID: 1294174708
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Intentionally vulnerable sandbox app for demonstrating AWS agent-based code review, penetration testing, and 5xx incident investigation on ECS Fargate, ALB, DynamoDB, and CloudWatch. Educational, non-production, MIT-0.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T08:36:01+00:00

### Short excerpt (up to 300 words)

> *Rendered with the Python Credentials for a **sandbox cd app git init

### README headings

- Sample: Vulnerable App for Security and DevOps Agents (intentionally vulnerable sandbox)
- The story
- Architecture
- Prerequisites
- 1. Deploy the app (~10-15 min incl. image build)
- for Docker instead:  CONTAINER_CLI=docker ./deploy.sh
- 2. Push the code to GitHub (for Security Agent code review)
- 3. Configure AWS Security Agent (us-east-1)
- 4. Configure AWS DevOps Agent (us-east-1)
- 5. Trigger the incident (for the DevOps Agent investigation)
- then generate some 5xx traffic:
- 6. Tear down (stop the cost)
- Planted vulnerabilities (what Security Agent should find)
- What the agents do on this app
- AWS Security Agent (make it secure)
- AWS DevOps Agent (debug and troubleshoot)
- Humans stay in the loop
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> *Rendered with the Python

### Technology and requirements: Prerequisites

> Credentials for a **sandbox

### Limitations and security: 2. Push the code to GitHub (for Security Agent code review)

> cd app git init

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 12,697 |
| Shell | 3,921 |
| Dockerfile | 504 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- app/Dockerfile (capture: captured)
- app/requirements.txt (capture: captured) — dependency clues: boto3, flask, gunicorn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 4
- Last updated: 2026-11-30T15:30:48Z
- Last pushed: 2026-08-18T17:41:18Z
- Topics: agents, aws-samples, cloudformation, demo, devops, ecs, fargate, flask, intentionally-vulnerable, python, security, security-testing

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-vulnerable-app-for-security-and-devops-agents)
- [README](https://github.com/aws-samples/sample-vulnerable-app-for-security-and-devops-agents/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-vulnerable-app-for-security-and-devops-agents/issues)
- [Releases](https://github.com/aws-samples/sample-vulnerable-app-for-security-and-devops-agents/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
