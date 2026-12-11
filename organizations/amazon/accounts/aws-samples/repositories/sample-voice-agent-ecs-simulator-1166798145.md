# aws-samples/sample-voice-agent-ecs-simulator

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-voice-agent-ecs-simulator](https://github.com/aws-samples/sample-voice-agent-ecs-simulator)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-voice-agent-ecs-simulator/blob/main/README.md)
- README blob SHA: 1d51f0709ce29ea362d0c6d40ca3830023b2024d
- README bytes captured: 7374
- README truncated at capture limit: False
- Repository ID: 1166798145
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T08:26:51+00:00

### Short excerpt (up to 300 words)

> This project implements a 1. AWS CLI configured aws ec2 describe-security-groups \

### README headings

- Voice Agent Simulator
- Description
- Architecture
- Prerequisites
- Deployment Steps
- 0. Set Environment Variables
- 1. Create Configuration File
- 2. Deploy Infrastructure Stack
- 3. Build and Push Docker Images
- 4. Deploy LiveKit Service Stack
- 5. Populate DynamoDB Table
- 6. Verify Deployment
- 7. Get SIP Task Public IP
- 8. Configure Twilio SIP Trunk
- Troubleshooting
- SIP Trunk Creation Fails with 401 Error
- Calls Rejected as "Inbound Flood"
- ECS Tasks Fail to Start - CannotPullContainerError
- Service Discovery DNS Not Resolving
- Verify Security Groups
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Description

> This project implements a

### Technology and requirements: Prerequisites

> 1. AWS CLI configured

### Limitations and security: Verify Security Groups

> aws ec2 describe-security-groups \

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 34,266 |
| Python | 21,003 |
| Shell | 13,048 |
| JavaScript | 1,767 |
| Dockerfile | 1,089 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- requirements.txt (capture: captured) — dependency clues: aioboto3, boto3, livekit, livekit-api, pipecat-ai, redis, strands-agents, strands-agents-tools, tenacity, websockets
- cdk/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, ts-node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-02-27T22:30:18Z
- Last pushed: 2026-02-26T15:14:33Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-voice-agent-ecs-simulator)
- [README](https://github.com/aws-samples/sample-voice-agent-ecs-simulator/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-voice-agent-ecs-simulator/issues)
- [Releases](https://github.com/aws-samples/sample-voice-agent-ecs-simulator/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
