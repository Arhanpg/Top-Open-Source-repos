# aws-samples/sample-udp-game-server-routing-with-quilkin-and-agones-on-eks

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-udp-game-server-routing-with-quilkin-and-agones-on-eks](https://github.com/aws-samples/sample-udp-game-server-routing-with-quilkin-and-agones-on-eks)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-udp-game-server-routing-with-quilkin-and-agones-on-eks/blob/main/README.md)
- README blob SHA: 415b8a2ba7ce18dfa1c7d2485aa1f695b7b90f12
- README bytes captured: 18546
- README truncated at capture limit: False
- Repository ID: 1260678673
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T08:13:47+00:00

### Short excerpt (up to 300 words)

> Two commands deploy the The game client (client/client.py) AWS CLI v2 configured These cross-cluster rules are

### README headings

- Multi-Cluster Game Server Infrastructure with Quilkin Relay
- Architecture Overview
- Quick Start
- Prerequisites
- Deploy
- 1. Create infrastructure (~15-20 min)
- 2. Deploy everything else (~10 min)
- Test
- Tear Down
- How It Works: The Client's Perspective
- How It Works: The xDS Control Plane
- Project Structure
- Configuration Details
- Quilkin Filter Chain
- Quilkin Image
- Cross-Cluster Communication
- Security Groups
- Understanding the Token
- Game Server
- Troubleshooting
- Proxy Shows Empty Endpoints
- Agent CrashLooping
- Relay CrashLooping
- Cannot Access Quilkin Cluster with kubectl
- Client Gets "no response - timeout"
- Game Server Pod Stuck (ImagePullBackOff / GameServer stuck on Scheduled)
- Pod Shows InvalidImageName (image is literally `${QUILKIN_IMAGE}`)
- Push Fails: "repository quilkin-gameserveratest does not exist" (zsh)
- How to Verify the Full Pipeline
- Relay — should show "serving management server on port 7800"

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick Start

> Two commands deploy the

### Architecture and design: How It Works: The Client's Perspective

> The game client (client/client.py)

### Technology and requirements: Prerequisites

> AWS CLI v2 configured

### Limitations and security: Security Groups

> These cross-cluster rules are

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 23,349 |
| Shell | 14,940 |
| Python | 8,725 |
| Dockerfile | 1,995 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- quilkin/Dockerfile (capture: captured)
- server/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-06-08T21:53:22Z
- Last pushed: 2026-06-08T15:32:31Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-udp-game-server-routing-with-quilkin-and-agones-on-eks)
- [README](https://github.com/aws-samples/sample-udp-game-server-routing-with-quilkin-and-agones-on-eks/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-udp-game-server-routing-with-quilkin-and-agones-on-eks/issues)
- [Releases](https://github.com/aws-samples/sample-udp-game-server-routing-with-quilkin-and-agones-on-eks/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
