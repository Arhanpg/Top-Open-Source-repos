# aws-samples/sample-SageMaker-TransformJob-ResilientLauncher

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-SageMaker-TransformJob-ResilientLauncher](https://github.com/aws-samples/sample-SageMaker-TransformJob-ResilientLauncher)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-SageMaker-TransformJob-ResilientLauncher/blob/main/README.md)
- README blob SHA: 6d31ef9ed66fa28bc2437fce7d88835622d4716f
- README bytes captured: 46165
- README truncated at capture limit: False
- Repository ID: 1429046362
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample library demonstrating capacity resilience patterns for SageMaker Batch Transform — instance-type fallback, parallel racing, cross-region failover, retries, and AI-powered instance selection.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T11:49:40+00:00

### Short excerpt (up to 300 words)

> launch_create_transform_job( ..., TransformResources={"InstanceType": "ml.g4dn.xlarge", pip install -e . +------------------------------------------------------------------+ +------------------------------+-----------------------------------+ +------------------------------v-----------------------------------+ +------------------------------+-----------------------------------+ pip install -e ".[dev]" **KMS-encrypted S3 objects**: Cross-region

### README headings

- SageMaker TransformJob Capacity-Resilient Launcher
- The Problem
- The Solution
- Common Usage Patterns
- ── Pattern 1: Drop-in replacement (passthrough) ─────────────────────
- No SDK params → identical to boto3
- ── Pattern 2: Manual fallback list ──────────────────────────────────
- You pick the types and order
- ── Pattern 3: Race your fallback list ───────────────────────────────
- All types submitted in parallel, first wins
- ── Pattern 4: Retry on capacity errors ──────────────────────────────
- Sequential + retry: each type retried before moving to next
- ── Pattern 5: Single type + retry (no expansion) ───────────────────
- Just retry this one type, nothing else
- ── Pattern 6: AI picks the types (Bedrock) ─────────────────────────
- Bedrock reasons about GPU memory, cost, quotas
- ── Pattern 7: AI picks the types (no Bedrock) ──────────────────────
- TypeExpander: deterministic, same-or-larger types, no permissions needed
- ── Pattern 8: Cross-region + race + retry ───────────────────────────
- Full resilience: race in each region, retry on capacity, multi-region
- ── Pattern 9: AI + cross-region ─────────────────────────────────────
- Bedrock picks types, then falls back across regions
- Installation
- From GitHub
- Clone the repository
- Install the sample library
- Install with dev dependencies for running tests
- As a dependency in another project
- As a git submodule (for monorepos)
- Quick Start

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Bedrock reasons about GPU memory, cost, quotas

> launch_create_transform_job( ..., TransformResources={"InstanceType": "ml.g4dn.xlarge",

### Getting started and usage: Install the sample library

> pip install -e .

### Architecture and design: Architecture

> +------------------------------------------------------------------+ +------------------------------+-----------------------------------+ +------------------------------v-----------------------------------+ +------------------------------+-----------------------------------+

### Technology and requirements: Install with dev dependencies for running tests

> pip install -e ".[dev]"

### Limitations and security: Edge Cases and Limitations

> **KMS-encrypted S3 objects**: Cross-region

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 122,405 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: boto3, botocore, hypothesis, pytest, pytest-cov

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-10-22T16:27:09Z
- Last pushed: 2026-10-22T00:29:39Z
- Topics: aws, batch-transform, capacity, cross-region, exponential-backoff, fallback, gpu, instance-type, resiliency, retry, sagemaker

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-SageMaker-TransformJob-ResilientLauncher)
- [README](https://github.com/aws-samples/sample-SageMaker-TransformJob-ResilientLauncher/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-SageMaker-TransformJob-ResilientLauncher/issues)
- [Releases](https://github.com/aws-samples/sample-SageMaker-TransformJob-ResilientLauncher/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
