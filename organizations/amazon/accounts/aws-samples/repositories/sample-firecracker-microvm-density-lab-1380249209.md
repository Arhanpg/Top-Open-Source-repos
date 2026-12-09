# aws-samples/sample-firecracker-microvm-density-lab

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-firecracker-microvm-density-lab](https://github.com/aws-samples/sample-firecracker-microvm-density-lab)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-firecracker-microvm-density-lab/blob/main/README.md)
- README blob SHA: a039ebd7cb211ef46fd0c857b4cb3f71a55917fa
- README bytes captured: 14227
- README truncated at capture limit: False
- Repository ID: 1380249209
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Measure and tune the density of single-tenant Firecracker microVMs on Amazon EC2 metal (CPU pinning, NUMA-aware placement, labsweep harness) for RL rollouts and agentic code execution. Companion repo for the AWS Compute Blog post "Scaling RL rollouts with Firecracker on Amazon EC2 metal."

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T15:15:39+00:00

### Short excerpt (up to 300 words)

> The diagram shows the Two steps: bake the The system packs many An AWS account with

### README headings

- Scaling RL rollouts with Firecracker on Amazon EC2 metal
- Architecture
- What is implemented in code, and what is production guidance
- Components
- What each component is responsible for
- Instance types
- Prerequisites
- Quick start
- Production deployment
- Scope
- Contributing
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: What is implemented in code, and what is production guidance

> The diagram shows the

### Getting started and usage: Quick start

> Two steps: bake the

### Architecture and design: Architecture

> The system packs many

### Technology and requirements: Prerequisites

> An AWS account with

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 404,975 |
| Shell | 158,725 |
| Rust | 95,440 |
| Python | 77,057 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- cdk/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs
- guest-agent/Cargo.toml (capture: captured) — dependency clues: libc
- host-agent/go.mod (capture: captured) — dependency clues: github.com/aws-samples/sample-firecracker-microvm-density-lab/lab, github.com/beorn7/perks, github.com/cespare/xxhash/v2, github.com/klauspost/compress, github.com/munnerz/goautoneg, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, golang.org/x/sys, google.golang.org/protobuf
- lab/go.mod (capture: captured)
- examples/dispatch/go.mod (capture: captured) — dependency clues: github.com/aws-samples/sample-firecracker-microvm-density-lab/lab

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-10-16T06:42:00Z
- Last pushed: 2026-10-20T21:50:14Z
- Topics: cpu-pinning, density, firecracker-sandbox, microvm, nitro, numa-aware, reinforcement-learning

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-firecracker-microvm-density-lab)
- [README](https://github.com/aws-samples/sample-firecracker-microvm-density-lab/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-firecracker-microvm-density-lab/issues)
- [Releases](https://github.com/aws-samples/sample-firecracker-microvm-density-lab/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
