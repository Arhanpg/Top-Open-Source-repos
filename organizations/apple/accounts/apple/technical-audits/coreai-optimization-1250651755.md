# apple/coreai-optimization

- Company: Apple
- Account: apple
- Repository: https://github.com/apple/coreai-optimization
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-07T02:12:17+00:00

## Project purpose

coreai-opt provides implementations of popular model optimizations such as quantization, palettization (codebook-based compression), and pruning, for PyTorch models, customized for deployment on Apple Silicon via Core AI.

## Why this project is used

A library for PyTorch model compression and optimizations for deployment via Core AI on Apple silicon.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, Makefile, C++
- Frameworks/libraries: Unknown / not established
- Dependency names: ninja, numpy, packaging, pydantic, pyyaml, rich, safetensors, setuptools, torch, torchao, tqdm
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/coreai_opt/__init__.py, src/coreai_opt/_about.py, src/coreai_opt/_plugins.py, src/coreai_opt/_utils/api_visibility_utils.py

## Setup and usage

- Installation: Install the latest release from PyPI:
- Installation: pip install coreai-opt
- Installation: uv pip install coreai-opt
- Usage: from coreai_opt.quantization import Quantizer, QuantizerConfig

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/apple/coreai-optimization/blob/main/README.md
- README SHA: a53e266cb6ca4fd3ab4799d05655e61f3c72730c
- Manifests: Makefile, pyproject.toml
- Sampled source files: src/coreai_opt/__init__.py, src/coreai_opt/_about.py, src/coreai_opt/_plugins.py, src/coreai_opt/_utils/api_visibility_utils.py
- Git tree state: captured
- Evidence fingerprint: 482fd85a042ccd17ffab218a4d488c38758f783260377dd23b999988dfb84f53

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
