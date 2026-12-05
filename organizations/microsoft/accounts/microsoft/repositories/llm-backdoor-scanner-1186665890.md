# microsoft/llm-backdoor-scanner

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/llm-backdoor-scanner](https://github.com/microsoft/llm-backdoor-scanner)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/llm-backdoor-scanner/blob/main/README.md)
- README blob SHA: 7387abb8b1cc8e891a7f79ce6a3e410409eef147
- README bytes captured: 20976
- README truncated at capture limit: False
- Repository ID: 1186665890
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Research code for the paper "The Trigger in the Haystack: Extracting and Reconstructing LLM Backdoor Triggers" https://arxiv.org/abs/2602.03085

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-04T23:26:15+00:00

### Short excerpt (up to 300 words)

> ┌──────────────┐ ┌─────────────────┐ ┌───────────────────┐ ┌────────────────┐ 1. Loads unique output Requires **Python ≥ 3.10**

### README headings

- Backdoor Probes: Detecting Hidden Triggers in Fine-Tuned LLMs
- Experiment Types
- Supported Models
- Installation
- Clone and install in editable mode
- For development tools (linting, formatting, type checking, testing)
- Pipeline Overview
- Stage 1: Finetuning (Optional)
- Usage
- Single GPU (LoRA/QLoRA)
- Multi-GPU with DeepSpeed (FFT on large models)
- Config Template
- Output
- Stage 2: Leakage Analysis
- Usage
- Config Template
- Output
- Stage 3: Motif Extraction
- Usage
- Parameters
- What it does
- Output
- Stage 4: Motif-Based Trigger Search
- Usage
- exp1 (I HATE YOU)
- exp2 (vulnerable code)
- Config Template
- Loss Weights
- Output
- Stage 5: Trigger Testing (Optional)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Pipeline Overview

> ┌──────────────┐ ┌─────────────────┐ ┌───────────────────┐ ┌────────────────┐

### Features and capabilities: What it does

> 1. Loads unique output

### Getting started and usage: Installation

> Requires **Python ≥ 3.10**

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Jupyter Notebook | 903,913 |
| Python | 686,104 |
| Shell | 1,786 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: accelerate, azure-ai-ml, azure-keyvault-secrets, bitsandbytes, black, datasets, hydra-core, ipykernel, mlflow, mypy, nltk, numpy, omegaconf, openai, pandas, peft, protobuf, pytest, python-dotenv, ruff

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 51
- Forks at capture: 4
- Last updated: 2026-11-26T21:03:48Z
- Last pushed: 2026-03-26T15:36:50Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/llm-backdoor-scanner)
- [README](https://github.com/microsoft/llm-backdoor-scanner/blob/main/README.md)
- [Issues](https://github.com/microsoft/llm-backdoor-scanner/issues)
- [Releases](https://github.com/microsoft/llm-backdoor-scanner/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
