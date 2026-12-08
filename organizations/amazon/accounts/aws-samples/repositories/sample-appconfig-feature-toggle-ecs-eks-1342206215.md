# aws-samples/sample-appconfig-feature-toggle-ecs-eks

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-appconfig-feature-toggle-ecs-eks](https://github.com/aws-samples/sample-appconfig-feature-toggle-ecs-eks)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-appconfig-feature-toggle-ecs-eks/blob/main/README.md)
- README blob SHA: ffa4bafa97b7a8bc2ae1795b950c6f29b8c47d2f
- README bytes captured: 14609
- README truncated at capture limit: False
- Repository ID: 1342206215
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T05:43:36+00:00

### Short excerpt (up to 300 words)

> A complete, deployable reference flowchart LR User -->|HTTP| **AWS CLI v2**, configured **No hardcoded credentials** —

### README headings

- Feature Flags for Containers (ECS & EKS) with AWS AppConfig
- Contents
- Demonstration only
- The problem it solves
- What's in this project
- Architecture
- How it works
- Prerequisites
- Project layout
- Deploy
- Capture the outputs (AppConfig IDs, role ARN, strategy IDs)
- Private ECR login (for push)
- Public ECR login (for the python:3.13-slim base image pull) — see tip below
- From the foundation stack outputs (step 1)
- Public frontend URL
- Toggle the feature flag
- Verify
- Flip it on, then watch the catalog switch to discounted prices within ~30s
- API endpoints
- Example response
- Key benefits
- Security considerations
- Cost
- Clean up
- ECR won't delete with images inside — empty the repos first
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Feature Flags for Containers (ECS & EKS) with AWS AppConfig

> A complete, deployable reference

### Architecture and design: Architecture

> flowchart LR User -->|HTTP|

### Technology and requirements: Prerequisites

> **AWS CLI v2**, configured

### Limitations and security: Security considerations

> **No hardcoded credentials** —

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HTML | 24,089 |
| Python | 19,010 |
| Dockerfile | 761 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- backend/Dockerfile (capture: captured)
- backend/requirements.txt (capture: captured) — dependency clues: boto3, flask, flask-cors, requests, werkzeug
- frontend/Dockerfile (capture: captured)
- frontend/requirements.txt (capture: captured) — dependency clues: boto3, flask, requests, werkzeug

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-10-02T12:34:14Z
- Last pushed: 2026-10-13T20:39:18Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-appconfig-feature-toggle-ecs-eks)
- [README](https://github.com/aws-samples/sample-appconfig-feature-toggle-ecs-eks/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-appconfig-feature-toggle-ecs-eks/issues)
- [Releases](https://github.com/aws-samples/sample-appconfig-feature-toggle-ecs-eks/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
