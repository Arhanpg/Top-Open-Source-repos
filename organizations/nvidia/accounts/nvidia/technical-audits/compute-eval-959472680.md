# NVIDIA/compute-eval

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/compute-eval
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T09:08:35+00:00

## Project purpose

A benchmark for evaluating LLM-generated CUDA code on **correctness** and **performance**.

## Why this project is used

Evaluating Large Language Models for CUDA Code Generation ComputeEval is a framework designed to generate and evaluate CUDA code from Large Language Models.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, C++, Cuda, Dockerfile, Shell, Makefile, C
- Frameworks/libraries: Unknown / not established
- Dependency names: huggingface_hub, pydantic, pyyaml
- Build/package tools: Docker build configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: compute_eval/evaluation/cli.py, compute_eval/generation/cli.py, compute_eval/generation/main.py, compute_eval/harbor/cli.py

## Setup and usage

- Usage: **Note:** This repository executes machine-generated CUDA code.
- Usage: While it's unlikely that the code is malicious, it could still pose potential risks.
- Usage: Therefore, all code execution requires the --mode flag to be set explicitly to podman or local.
- Usage: We strongly recommend using Podman mode or a sandbox environment (e.g., a virtual machine) when running generated code to minimize security risks.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/compute-eval/blob/main/README.md
- README SHA: 89a8fe68cbca6d711a34e88fb9b4a622872029dd
- Manifests: pyproject.toml, compute_eval/cuda_tools/Makefile, docker/harbor-agent/Dockerfile
- Sampled source files: compute_eval/evaluation/cli.py, compute_eval/generation/cli.py, compute_eval/generation/main.py, compute_eval/harbor/cli.py
- Git tree state: captured
- Evidence fingerprint: 3b0e076ce669a0fa4c51f64fd1e4155942eb69a12bcbff04007fe159697dc629

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
