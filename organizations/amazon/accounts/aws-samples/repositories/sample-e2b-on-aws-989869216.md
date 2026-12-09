# aws-samples/sample-e2b-on-aws

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-e2b-on-aws](https://github.com/aws-samples/sample-e2b-on-aws)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-e2b-on-aws/blob/main/README.md)
- README blob SHA: c54ea0cc03260f1d3fb563c131bd2046ed351500
- README bytes captured: 35052
- README truncated at capture limit: False
- Repository ID: 989869216
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

E2B on AWS

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:40:25+00:00

### Short excerpt (up to 300 words)

> E2B on AWS provides Before deploying to production, See CONTRIBUTING for more

### README headings

- E2B on AWS
- 📋 Table of Contents
- ✨ Introduction
- Upstream version
- 📦 Prerequisites
- 🚀 Deployment (New VPC)
- Step 1 — Deploy CloudFormation Stack
- Client node placement
- 1. Record the new value on the stack, keeping the deployed template.
- Skip this step if the stack was created from a template without
- ClientSubnetType, or if CloudFormation wants to replace the bastion because
- the Ubuntu AMI moved on since the stack was created (the stack policy stops
- that update). terraform only reads what step 2 writes.
- 2. On the bastion. The chain reads the value from /opt/config.properties, which
- the init step wrote when the stack was created. Do not rerun --only init for
- this: it rewrites the file from the stack outputs and drops what later steps
- appended to it.
- 3. Replace the client nodes; terraform applies the change without refreshing them.
- Client CPU and where templates are built
- A new client type only reaches new instances: replace every client node
- (aws autoscaling terminate-instance-in-auto-scaling-group ... per node) and
- check the CPU model on each before building anything.
- Step 2 — Validate Domain Certificate
- Step 3 — Connect to Bastion Machine
- Option A: SSH with your key pair
- Option B: AWS Session Manager from the EC2 console
- Step 4 — Run the Deployment (or Watch It Run)
- Step 5 — Configure DNS Records (Cloudflare)
- Deploy the logging module
- Query the logs

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: ✨ Introduction

> E2B on AWS provides

### Technology and requirements: 📦 Prerequisites

> Before deploying to production,

### Limitations and security: 🔐 Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 7,811,553 |
| Shell | 281,381 |
| Python | 122,649 |
| PLpgSQL | 102,489 |
| HCL | 100,820 |
| Makefile | 63,857 |
| HTML | 31,627 |
| Go Template | 13,832 |
| Nix | 8,832 |
| Smarty | 8,156 |
| Dockerfile | 7,966 |
| GDB | 4,228 |
| TypeScript | 562 |
| JavaScript | 367 |
| Just | 33 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- tests/Makefile (capture: captured)
- tests/package.json (capture: captured) — dependency clues: dotenv, e2b
- firecracker/fc-kernels/Makefile (capture: captured)
- firecracker/fc-versions/pyproject.toml (capture: captured) — dependency clues: anthropic
- packages/api/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 90
- Forks at capture: 32
- Last updated: 2026-11-13T12:36:45Z
- Last pushed: 2026-11-26T07:39:59Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-e2b-on-aws)
- [README](https://github.com/aws-samples/sample-e2b-on-aws/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-e2b-on-aws/issues)
- [Releases](https://github.com/aws-samples/sample-e2b-on-aws/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
