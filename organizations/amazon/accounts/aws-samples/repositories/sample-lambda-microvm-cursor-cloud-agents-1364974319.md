# aws-samples/sample-lambda-microvm-cursor-cloud-agents

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-lambda-microvm-cursor-cloud-agents](https://github.com/aws-samples/sample-lambda-microvm-cursor-cloud-agents)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-lambda-microvm-cursor-cloud-agents/blob/main/README.md)
- README blob SHA: 00ee15bc37355acb31a23fd1fb00bf4b6c6a340f
- README bytes captured: 22127
- README truncated at capture limit: False
- Repository ID: 1364974319
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:38:27+00:00

### Short excerpt (up to 300 words)

> COPY entrypoint.sh hook.py /opt/cursor/ A controller launches one An AWS account with This template is a

### README headings

- Run Cursor cloud agents on AWS Lambda MicroVMs
- How it works
- Key properties
- Pool and repo modes
- Any-repo mode
- Repo-bound mode
- Prerequisites
- Deploy
- Bring your own ECR image
- Dockerfile
- linux/arm64 (this template’s guests are aarch64). Linux, snapshot-compatible.
- Image must be reachable from Lambda build (public internet or ECR in this account).
- Ensure git, python3, curl, tar, and awscli if the CI image does not already
- have them (package manager depends on FROM).
- install cursor-agent for linux/arm64 (same RUN as the stock Dockerfile)
- IAM (private ECR)
- Architecture
- Run a cloud agent
- Alternative: run the controller locally
- Read the key from SSM at runtime rather than pasting it into your shell.
- Monitoring
- Troubleshooting
- Scope and limitations
- Related resources
- License
- Trademarks
- Disclaimer

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: install cursor-agent for linux/arm64 (same RUN as the stock Dockerfile)

> COPY entrypoint.sh hook.py /opt/cursor/

### Architecture and design: How it works

> A controller launches one

### Technology and requirements: Prerequisites

> An AWS account with

### Limitations and security: Scope and limitations

> This template is a

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 9,671 |
| Python | 9,532 |
| Dockerfile | 5,589 |
| HTML | 4,182 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- controller/Dockerfile (capture: captured)
- microvm-image/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-09-10T22:21:55Z
- Last pushed: 2026-09-10T22:20:01Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-lambda-microvm-cursor-cloud-agents)
- [README](https://github.com/aws-samples/sample-lambda-microvm-cursor-cloud-agents/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-lambda-microvm-cursor-cloud-agents/issues)
- [Releases](https://github.com/aws-samples/sample-lambda-microvm-cursor-cloud-agents/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
