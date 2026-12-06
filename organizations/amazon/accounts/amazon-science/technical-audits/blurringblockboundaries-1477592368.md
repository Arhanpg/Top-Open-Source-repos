# amazon-science/BlurringBlockBoundaries

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/BlurringBlockBoundaries
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T09:27:44+00:00

## Project purpose

Code for *Blurring the Block Boundaries: Overlapping Block Denoising for Efficient Diffusion Language Models* (arXiv:2611.14387). It reproduces the main results table (DiffusionGemma 26B, LLaDA 2.1 flash 100B, LLaDA 2.1 mini 16B; base vs. B3; 10 benchmarks), the threshold Pareto sweep, the block-size ablation and the FlowBlock / MBD-LMs baselines.

## Why this project is used

Code for *Blurring the Block Boundaries: Overlapping Block Denoising for Efficient Diffusion Language Models* (arXiv:2611.14387). It reproduces the main results table (DiffusionGemma 26B, LLaDA 2.1 flash 100B, LLaDA 2.1 mini 16B; base vs. B3; 10 benchmarks), the threshold Pareto sweep, the block-size ablation and the FlowBlock / MBD-LMs baselines.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: accelerate, evalplus, lm-eval, math_verify, pyyaml
- Build/package tools: Docker build configuration, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: b3/__init__.py, b3/baselines/__init__.py, b3/baselines/flowblock.py, b3/baselines/mbdlms.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-science/BlurringBlockBoundaries/blob/main/README.md
- README SHA: e02efe75c1ebb8f07ed374df00ec5db6c7ab80dd
- Manifests: Dockerfile, pyproject.toml, requirements.txt
- Sampled source files: b3/__init__.py, b3/baselines/__init__.py, b3/baselines/flowblock.py, b3/baselines/mbdlms.py
- Git tree state: captured
- Evidence fingerprint: 1b39dafdbff7a65918def59be92109db4576e10d19365f96b9df526da41abd47

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
