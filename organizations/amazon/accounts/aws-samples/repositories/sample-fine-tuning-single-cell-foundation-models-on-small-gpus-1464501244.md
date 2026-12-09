# aws-samples/sample-fine-tuning-single-cell-foundation-models-on-small-gpus

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-fine-tuning-single-cell-foundation-models-on-small-gpus](https://github.com/aws-samples/sample-fine-tuning-single-cell-foundation-models-on-small-gpus)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-fine-tuning-single-cell-foundation-models-on-small-gpus/blob/main/README.md)
- README blob SHA: e4e09bcf545d52e15ce033f3cfb5c1cad31b474f
- README bytes captured: 82976
- README truncated at capture limit: False
- Repository ID: 1464501244
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T15:13:38+00:00

### Short excerpt (up to 300 words)

> .h5ad / .loom ──tokenize──▶ Geneformer's pretrained weights are **Config-driven.** Every run is Python 3.11–3.12 uv for launch.py resolves a tagged

### README headings

- Fine-tuning Geneformer and scGPT on readily-available GPUs
- What it does
- All CLI subcommands
- How it works
- Models
- Geneformer presets
- scGPT presets
- Backends (Geneformer + scGPT)
- scGPT fine-tune on PBMC3k (GPU + the scgpt-ft image):
- 4-bit quantization (QLoRA) and where the memory actually goes
- What QLoRA does, concretely
- Which weights are 4-bit, and which are *not*
- Why activations are **not** quantized (the key point)
- Memory by model size × batch size
- Local setup
- Requirements
- Install
- 1. Clone Geneformer code (LFS files land as small pointer stubs — that's fine)
- 2. Env + project + the Geneformer package (code)
- 3. Fetch the real weights + dictionaries over HTTPS (no git-lfs needed)
- Quickstart (local)
- Full tokenize -> finetune smoke test on tiny synthetic data, CPU-only, ~1 min.
- CPU vs GPU vs MPS
- Remote training on AWS
- Architecture
- One-time setup (per account)
- Deploy — build & push the training image
- 1. Stage the source zip (CodeBuild reads it as input).
- 2. Trigger the build (buildspec.yml: ECR login → docker build → push a unique `b<build number>` tag, plus the moving tag while the repository
- is still mutable; logs a BUILD_MANIFEST line and the ECR scan report).

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: What it does

> .h5ad / .loom ──tokenize──▶

### Getting started and usage: Install

> Geneformer's pretrained weights are

### Architecture and design: How it works

> **Config-driven.** Every run is

### Technology and requirements: Requirements

> Python 3.11–3.12 uv for

### Limitations and security: Security options

> launch.py resolves a tagged

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 611,795 |
| Shell | 29,742 |
| Dockerfile | 6,962 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: accelerate, anndata, bitsandbytes, certifi, datasets, filelock, fsspec, loompy, matplotlib, numpy, optuna, optuna-integration, pandas, peft, pillow, pydantic, pytest, pyyaml, rich, ruff
- sagemaker/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-11-20T18:34:16Z
- Last pushed: 2026-12-02T20:28:47Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-fine-tuning-single-cell-foundation-models-on-small-gpus)
- [README](https://github.com/aws-samples/sample-fine-tuning-single-cell-foundation-models-on-small-gpus/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-fine-tuning-single-cell-foundation-models-on-small-gpus/issues)
- [Releases](https://github.com/aws-samples/sample-fine-tuning-single-cell-foundation-models-on-small-gpus/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
