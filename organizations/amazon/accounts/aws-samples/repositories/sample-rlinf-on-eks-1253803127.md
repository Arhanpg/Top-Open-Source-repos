# aws-samples/sample-rlinf-on-eks

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-rlinf-on-eks](https://github.com/aws-samples/sample-rlinf-on-eks)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-rlinf-on-eks/blob/main/README.md)
- README blob SHA: 1bf03b6ca022100dd910708e56c677fe506ee078
- README bytes captured: 26147
- README truncated at capture limit: False
- Repository ID: 1253803127
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T11:24:24+00:00

### Short excerpt (up to 300 words)

> **RL Algorithms**: GRPO (Group Deploy the RLinf ManiSkill AWS account with GPU

### README headings

- RLinf-on-EKS
- About RLinf
- Architecture
- Single-Node PPO Training (ManiSkill / LIBERO (Lifelong Embodied Robot Operation))
- Multi-Node SFT (Supervised Fine-Tuning) (DreamZero)
- Quick Start: Deploy RLinf ManiSkill PPO
- Prerequisites
- Steps
- 1. Clone and configure
- Configure the Region and Availability Zone.
- ManiSkill (and LIBERO + pi0) run on one g7e.12xlarge (2x RTX PRO 6000) in the gpu-sim pool.
- DreamZero and Wan need p-class nodes in the gpu-training pool: see "GPU Capacity" below.
- 2. Provision infrastructure (~20 min)
- 3. Build and push container image (~45-50 min via CodeBuild)
- Poll until SUCCEEDED: watch -n30 "aws codebuild batch-get-builds --ids $BUILD_ID --query 'builds[0].buildStatus' --output text"
- 4. Stage model weights (per-example)
- 5. Validate container (on the gpu-sim pool, where ManiSkill runs; container-test.yaml
- is the same test for the gpu-training pool with EFA)
- 6. Launch training
- Teardown
- Delete training job
- Full teardown (destroys everything in reverse layer order)
- Training Examples
- Build a slim image (profiles)
- Build a profile (tagged <profile>-<timestamp> and <profile>-latest; never :latest)
- Custom profile: name it and pass venv:model:env tuples (upstream requirements/install.sh)
- Point manifests at the profile image
- Repository Structure
- Prerequisites and Setup
- Software

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: About RLinf

> **RL Algorithms**: GRPO (Group

### Getting started and usage: Quick Start: Deploy RLinf ManiSkill PPO

> Deploy the RLinf ManiSkill

### Technology and requirements: Prerequisites

> AWS account with GPU

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 81,518 |
| Shell | 78,422 |
| Python | 9,696 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- examples/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-11-11T03:29:04Z
- Last pushed: 2026-11-11T02:28:59Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-rlinf-on-eks)
- [README](https://github.com/aws-samples/sample-rlinf-on-eks/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-rlinf-on-eks/issues)
- [Releases](https://github.com/aws-samples/sample-rlinf-on-eks/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
