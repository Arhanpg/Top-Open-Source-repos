# aws-samples/sample-vllm-multinode

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-vllm-multinode](https://github.com/aws-samples/sample-vllm-multinode)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-vllm-multinode/blob/main/README.md)
- README blob SHA: bbcb8bb03d109793a0d95fbe8f3233e20fb63f6a
- README bytes captured: 31738
- README truncated at capture limit: False
- Repository ID: 1492521454
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Serve an open-weight LLM that is too large for one GPU instance on four Amazon EC2 g6.48xlarge instances with vLLM: tensor parallelism inside each instance, pipeline parallelism across instances over EFA. Deployed with AWS CDK, tested in the AWS European Sovereign Cloud.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-16T06:46:21+00:00

### Short excerpt (up to 300 words)

> A clone of this The instances are in

### README headings

- Multi-node LLM inference with vLLM on Amazon EC2 G6
- What it deploys
- Prerequisites
- Access modes
- Deploy
- route OPERATOR_CIDR to the VPC (see Access modes), then:
- Use
- Verify
- Benchmark
- Clean up
- Costs
- Security
- Known limitations and upstream issues
- What this sample leaves out
- Develop and test
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Prerequisites

> A clone of this

### Limitations and security: Security

> The instances are in

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 44,738 |
| Python | 44,393 |
| TypeScript | 42,283 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured)
- infra/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, tsx, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-12-11T13:47:51Z
- Last pushed: 2026-12-11T13:50:51Z
- Topics: aws, ec2, genai, sovereign-ai, vllm-serve

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-vllm-multinode)
- [README](https://github.com/aws-samples/sample-vllm-multinode/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-vllm-multinode/issues)
- [Releases](https://github.com/aws-samples/sample-vllm-multinode/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
