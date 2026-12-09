# aws-samples/sample-litellm-bedrock-gateway-on-eks

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-litellm-bedrock-gateway-on-eks](https://github.com/aws-samples/sample-litellm-bedrock-gateway-on-eks)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-litellm-bedrock-gateway-on-eks/blob/main/README.md)
- README blob SHA: d9ddf3042ff9eeb0ac3f1485692cfc95f0553228
- README bytes captured: 55496
- README truncated at capture limit: False
- Repository ID: 1294529060
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Production-grade LiteLLM to Amazon Bedrock model gateway on Amazon EKS, built with AWS CDK. Four progressive network-isolation layers: public, same-region VPC endpoint, cross-region, and cross-account.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:50:27+00:00

### Short excerpt (up to 300 words)

> English | 中文 The diagram below shows The ALB's exposure mode

### README headings

- LiteLLM → Bedrock: a production-grade model gateway on EKS
- Table of contents
- What LiteLLM Proxy solves
- Architecture
- The four progressive layers
- L1 · Public entry point (simplest)
- L2 · Same-region VPCE (+ private network)
- L3 · Cross-region US Inference Profile (+ cross-region private network)
- L4 · Cross-account unified management (+ cross-account)
- Two special model-ID forms
- A few global settings worth reusing
- Request flow
- Deployment as a set of multiple-choice questions
- then create the litellm-db secret (see below) — pods stay in ContainerCreating without it
- cleanup:
- The one step CDK cannot do for you: the `litellm-db` secret
- ★ Aurora 生成的密码含 / + = 等字符，必须 URL 编码，否则连接串会被解析坏
- read the master key back later:
- `kubectl` access after deploy
- CPU architecture (Graviton by default)
- Compute platform (EKS vs ECS)
- Preflight
- toolchain
- identity & region (must be a non-production account!)
- code must compile, test and synth clean (default config AND the L3-enabled config)
- CDK bootstrap (once per account+region)
- Bedrock model access: confirm the target region has access to the models
- L1 security design (three modes)
- The technical core of `allowlist-exclude`: the CIDR complement
- CDK-level hard validation (`assertNotWorldOpen`): fail-closed by default, informed-consent to allow

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> English | 中文

### Architecture and design: Architecture

> The diagram below shows

### Limitations and security: L1 security design (three modes)

> The ALB's exposure mode

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 282,582 |
| Shell | 104,722 |
| Python | 40,513 |
| JavaScript | 7,635 |
| Makefile | 4,041 |
| Dockerfile | 253 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- package.json (capture: captured) — dependency clues: @aws-cdk/lambda-layer-kubectl-v31, @jest/transform, @jest/types, @types/jest, @types/node, aws-cdk, aws-cdk-lib, babel-jest, constructs, jest, jest-util, ts-jest, ts-node, typescript
- docker/mock-bedrock/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 5
- Forks at capture: 3
- Last updated: 2026-08-29T13:59:13Z
- Last pushed: 2026-10-17T11:36:07Z
- Topics: amazon-bedrock, amazon-eks, aws-cdk, generative-ai, litellm, llm-gateway, typescript

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-litellm-bedrock-gateway-on-eks)
- [README](https://github.com/aws-samples/sample-litellm-bedrock-gateway-on-eks/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-litellm-bedrock-gateway-on-eks/issues)
- [Releases](https://github.com/aws-samples/sample-litellm-bedrock-gateway-on-eks/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
