# aws-samples/sample-agent-containment-response

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agent-containment-response](https://github.com/aws-samples/sample-agent-containment-response)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agent-containment-response/blob/main/README.md)
- README blob SHA: 1c5fd85aee2b3eb6fe7f7b86ecd3519e6a6536e5
- README bytes captured: 14214
- README truncated at capture limit: False
- Repository ID: 1302578192
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T13:34:37+00:00

### Short excerpt (up to 300 words)

> The architecture separates the Anomalous API call patterns 1. Clone the repository The architecture separates the Before deploying, you need: Creates the immutable S3

### README headings

- AI agent containment breach detection and response
- Architecture overview
- Prerequisites
- ~/.aws/config
- ... your credential configuration
- ... your credential configuration
- ... your credential configuration
- Getting started
- Deployment
- Phase 1: Deploy independent stacks
- Step 1: Deploy AuditStack (Security Account)
- Step 2: Deploy AgentSandboxStack (Agent Execution Account)
- Example outputs (your values will differ):
- AgentSandboxStack.ClusterArn = arn:aws:ecs:us-east-1:111111111111:cluster/agent-cluster
- AgentSandboxStack.SecurityGroupId = sg-0abc123def456
- AgentSandboxStack.VpcId = vpc-0xyz789
- AgentSandboxStack.NlbArn = arn:aws:elasticloadbalancing:us-east-1:111111111111:loadbalancer/net/...
- AgentSandboxStack.TaskRoleName = AgentTaskRole
- Phase 2: Deploy monitoring stacks
- Step 3: Deploy WatchdogStack (Security Account)
- Step 4: Deploy WorkloadStack (Workload Account) (optional)
- Configuration reference
- Security controls
- R1: Trust separation
- R2: Behavioral detection (GuardDuty ECS Runtime Monitoring)
- R3: Independent integrity monitoring
- R4: Adversarial audit isolation
- R5: Capability envelope enforcement
- Testing
- Unit tests

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Architecture overview

> The architecture separates the

### Features and capabilities: R5: Capability envelope enforcement

> Anomalous API call patterns

### Getting started and usage: Getting started

> 1. Clone the repository

### Architecture and design: Architecture overview

> The architecture separates the

### Technology and requirements: Prerequisites

> Before deploying, you need:

### Limitations and security: Step 1: Deploy AuditStack (Security Account)

> Creates the immutable S3

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 120,659 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-07-24T07:29:00Z
- Last pushed: 2026-07-28T10:39:34Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agent-containment-response)
- [README](https://github.com/aws-samples/sample-agent-containment-response/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agent-containment-response/issues)
- [Releases](https://github.com/aws-samples/sample-agent-containment-response/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
