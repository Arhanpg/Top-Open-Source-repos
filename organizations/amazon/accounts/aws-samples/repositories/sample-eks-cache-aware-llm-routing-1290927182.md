# aws-samples/sample-eks-cache-aware-llm-routing

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-eks-cache-aware-llm-routing](https://github.com/aws-samples/sample-eks-cache-aware-llm-routing)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-eks-cache-aware-llm-routing/blob/main/README.md)
- README blob SHA: 85b5a0e4ad87e0675c3f189a3bedb25ef765321d
- README bytes captured: 14287
- README truncated at capture limit: False
- Repository ID: 1290927182
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:55:12+00:00

### Short excerpt (up to 300 words)

> When serving LLMs at [x] Precise KV-cache-aware routing kubectl apply -f https://raw.githubusercontent.com/NVIDIA/k8s-device-plugin/v0.14.5/nvidia-device-plugin.yml 1. **vLLM pods publish AWS account with permissions See CONTRIBUTING for information

### README headings

- Cache-Aware LLM Routing on Amazon EKS with Gateway API Inference Extension and llm-d
- Table of Contents
- Features
- Overview
- Architecture
- How It Works
- Request Flow
- Components
- Benchmark Results
- Prerequisites
- Deployment
- One-Command Deploy (~25 minutes)
- Step-by-Step Deployment
- 1. Create EKS Cluster (~15 minutes)
- 2. Install NVIDIA Device Plugin
- 3. Deploy vLLM with KVEvents (~5 minutes for model loading)
- Create namespace and HuggingFace token secret
- Deploy vLLM (8 replicas with prefix caching + ZMQ KVEvents)
- Wait for pods to be ready
- 4. Install Gateway API and Envoy Gateway (~3 minutes)
- Gateway API CRDs
- Envoy Gateway
- Gateway and GatewayClass
- 5. Deploy llm-d Router with Precise Scorer (~2 minutes)
- Create HF token for tokenizer sidecar
- Deploy via Helm
- Running the Benchmark
- Deploy benchmark runner
- Install dependencies
- Discover the cache-aware endpoint

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> When serving LLMs at

### Features and capabilities: Features

> [x] Precise KV-cache-aware routing

### Getting started and usage: 2. Install NVIDIA Device Plugin

> kubectl apply -f https://raw.githubusercontent.com/NVIDIA/k8s-device-plugin/v0.14.5/nvidia-device-plugin.yml

### Architecture and design: How It Works

> 1. **vLLM pods publish

### Technology and requirements: Prerequisites

> AWS account with permissions

### Limitations and security: Security

> See CONTRIBUTING for information

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 10,299 |
| Shell | 8,920 |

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
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-07-14T21:14:10Z
- Last pushed: 2026-07-06T10:59:03Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-eks-cache-aware-llm-routing)
- [README](https://github.com/aws-samples/sample-eks-cache-aware-llm-routing/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-eks-cache-aware-llm-routing/issues)
- [Releases](https://github.com/aws-samples/sample-eks-cache-aware-llm-routing/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
