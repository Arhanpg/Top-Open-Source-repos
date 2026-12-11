# aws-samples/sample-vla-hub-on-aws

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-vla-hub-on-aws](https://github.com/aws-samples/sample-vla-hub-on-aws)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-vla-hub-on-aws/blob/main/README.md)
- README blob SHA: 13a6d0abadced41b9ac20f56532ddeb636cb403f
- README bytes captured: 23304
- README truncated at capture limit: False
- Repository ID: 1251039423
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T08:24:52+00:00

### Short excerpt (up to 300 words)

> The cloud lock-in is Robot / Sim Client npm install npm run **No hardware on hand.**

### README headings

- vla-hub
- Model Selection Policy
- Capability Matrix
- Scenario fit
- Where each model sits on the spectrum
- Architecture
- Stacks
- Quick Start
- Prerequisites
- Phase 1: Build container images
- GR00T N1.6 / N1.7: require HuggingFace token in Secrets Manager
- (default secret name: gr00t/hf-token; override with -c hfTokenSecretName=<name>)
- π0.5: no token needed (public GCS checkpoint)
- OpenVLA-7B: HuggingFace public model — token only needed for rate-limit
- SmolVLA-450M: HuggingFace public model
- LAP-3B: HuggingFace public model (checkpoint ~12.4 GB baked in at build; PaliGemma
- tokenizer from gs://big_vision pre-baked too). No token needed.
- Phase 2: Deploy inference stacks
- GR00T N1.6
- GR00T N1.7
- π0.5
- OpenVLA-7B
- SmolVLA-450M
- LAP-3B (served from VlaHubStack — override the lap image URI via context)
- Optional CDK context overrides
- Stack outputs
- gRPC Interfaces
- Instance Type Selection
- Docker Contexts
- Design FAQ

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: What carries over from the cloud track vs. what is new?

> The cloud lock-in is

### Architecture and design: Architecture

> Robot / Sim Client

### Technology and requirements: Prerequisites

> npm install npm run

### Limitations and security: Honest limitations

> **No hardware on hand.**

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 89,559 |
| TypeScript | 75,775 |
| Shell | 35,649 |
| Dockerfile | 27,720 |
| JavaScript | 2,163 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, jest, ts-jest, ts-node, typescript
- docker/gr00t-n16/Dockerfile (capture: captured)
- docker/gr00t-n17/Dockerfile (capture: captured)
- docker/lap/Dockerfile (capture: captured)
- docker/molmoact2/Dockerfile (capture: captured)
- docker/openvla/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 5
- Forks at capture: 0
- Last updated: 2026-08-25T21:47:22Z
- Last pushed: 2026-07-02T17:40:56Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-vla-hub-on-aws)
- [README](https://github.com/aws-samples/sample-vla-hub-on-aws/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-vla-hub-on-aws/issues)
- [Releases](https://github.com/aws-samples/sample-vla-hub-on-aws/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
