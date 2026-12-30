# NVIDIA/model-distillation-finetuning-recipes

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/model-distillation-finetuning-recipes
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T21:18:23+00:00

## Project purpose

Reference PyTorch recipes for LoRA supervised fine-tuning, logit-based knowledge distillation, and decision-model fine-tuning. The code is intentionally compact: Hugging Face models, PEFT adapters, torch.distributed, and explicit training loops without a trainer framework.

## Why this project is used

Reference PyTorch recipes for LoRA supervised fine-tuning and logit-based knowledge distillation with FSDP2. The code is intentionally compact: Hugging Face models, PEFT adapters, torch.distributed, and explicit training loops without a trainer framework.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, Dockerfile, Jinja
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: scripts/decision_model/cli.py, configs/__init__.py, scripts/__init__.py, scripts/causal_lm/__init__.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/model-distillation-finetuning-recipes/blob/main/README.md
- README SHA: ea73b20f17b0a6a400af4bae863ed4ab94a1fcbd
- Manifests: pyproject.toml, docker/Dockerfile
- Sampled source files: scripts/decision_model/cli.py, configs/__init__.py, scripts/__init__.py, scripts/causal_lm/__init__.py
- Git tree state: captured
- Evidence fingerprint: d2d73751e0e587a5a1e9d77373a167198c3a9a43b4145d4e3887bc2da61a0d48

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
