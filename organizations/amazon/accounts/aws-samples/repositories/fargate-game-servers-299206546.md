# aws-samples/fargate-game-servers

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/fargate-game-servers](https://github.com/aws-samples/fargate-game-servers)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/fargate-game-servers/blob/master/README.md)
- README blob SHA: eac4ae80fdd2ab7132f0042acf5fc0afe5741a26
- README bytes captured: 29883
- README truncated at capture limit: False
- Repository ID: 299206546
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This repository contains an example solution on how to scale a fleet of game servers on AWS Fargate on Elastic Container Service and route players to game sessions using a Serverless backend. Game Server data is stored in ElastiCache Redis. All resources are deployed with Infrastructure as Code using CloudFormation, Serverless Application Model, Docker and bash/powershell scripts. By leveraging AWS Fargate for your game servers you don't need to manage the underlying virtual machines.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T01:47:04+00:00

### Short excerpt (up to 300 words)

> Scales ECS Fargate Tasks

### README headings

- Game Server Hosting on AWS Fargate
- Key Features
- Contents
- Architecture Diagram
- Important Notes on Service Limits and Scaling
- Preliminary Setup
- Deployment With Bash Scripts
- Deployment With Powershell Scripts
- Implementation Overview
- Infrastructure
- Serverless Backend Services
- Scaler Functionality Details
- Game Server Status Update Functionality Details
- Requesting Game Session Functionality Details
- Game Server
- Game Client
- Cleaning Up Resources
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Key Features

> Scales ECS Fargate Tasks

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| C# | 55,668 |
| Python | 32,354 |
| PowerShell | 8,902 |
| Shell | 8,523 |
| Dockerfile | 158 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- LinuxServerBuild/Dockerfile (capture: captured)
- BackendServices/functions/requirements.txt (capture: captured) — dependency clues: redis

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 49
- Forks at capture: 4
- Last updated: 2026-02-24T16:08:16Z
- Last pushed: 2022-11-08T21:35:40Z
- Topics: aws, ecs, fargate, game-server, serverless

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/fargate-game-servers)
- [README](https://github.com/aws-samples/fargate-game-servers/blob/master/README.md)
- [Issues](https://github.com/aws-samples/fargate-game-servers/issues)
- [Releases](https://github.com/aws-samples/fargate-game-servers/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
