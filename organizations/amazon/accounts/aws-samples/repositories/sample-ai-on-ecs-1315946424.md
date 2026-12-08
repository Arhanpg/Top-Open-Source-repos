# aws-samples/sample-ai-on-ecs

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-ai-on-ecs](https://github.com/aws-samples/sample-ai-on-ecs)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-ai-on-ecs/blob/main/README.md)
- README blob SHA: 288663bcd66deecf6bc674a11fd3d1d8f372022c
- README bytes captured: 13974
- README truncated at capture limit: False
- Repository ID: 1315946424
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Terraform blueprints for running AI/ML workloads on Amazon ECS - vLLM, Triton, and TEI on GPU, Inferentia2, and Fargate

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T03:55:28+00:00

### Short excerpt (up to 300 words)

> **GPU + Inferentia2 support** cd inference/blueprints/managed-instances/vllm-standalone/terraform The blueprints default to

### README headings

- AI on ECS
- Quick Start
- Copy the example config and edit with your values
- Edit terraform.tfvars (set region, model, instance types, etc.)
- Cleanup
- Blueprints
- Features
- Project Structure
- Using an Existing VPC
- Instance Selection
- Only use G5 instances (A10G GPU, 24 GB VRAM)
- Only use G6e instances (L40S GPU, 48 GB VRAM) — validate GPU registration first
- Inferentia2 (for the llama3-inf2 blueprint)
- Supported Models
- Security Hardening
- Securing the endpoint
- Known trade-offs left as-is
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> **GPU + Inferentia2 support**

### Getting started and usage: Quick Start

> cd inference/blueprints/managed-instances/vllm-standalone/terraform

### Limitations and security: Security Hardening

> The blueprints default to

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 273,576 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 2
- Last updated: 2026-11-30T03:48:18Z
- Last pushed: 2026-07-30T11:19:21Z
- Topics: amazon-ecs, aws-neuron, fargate, inferentia, llm-inference, terraform, vllm

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-ai-on-ecs)
- [README](https://github.com/aws-samples/sample-ai-on-ecs/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-ai-on-ecs/issues)
- [Releases](https://github.com/aws-samples/sample-ai-on-ecs/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
