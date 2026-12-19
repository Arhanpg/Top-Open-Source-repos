# amazon-science/incremental-parsing

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/incremental-parsing
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T14:50:03+00:00

## Project purpose

This repository contains code to perform incremental parsing for Python for constrained generation of code by LLMs. It is a reference implementation of the following paper and please cite it if you find the repo useful.

## Why this project is used

Incremental Python parser for constrained generation of code by LLMs.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python, Rust, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: accelerate, ansi, bitsandbytes, cchardet, datasets, hapless, jupyter, lark, matplotlib, maturin, mypy, networkx, numpy, pandas, pyo3, regex, scikit-learn, scipy, tokenizers, torch, torchaudio, torchvision, tqdm, transformers, types-regex, types-tqdm, types-urllib3, urllib3
- Build/package tools: Cargo manifest, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/lib.rs, src/bridge.rs, src/bridge/bnf.rs, src/bridge/charts.rs

## Setup and usage

- Installation: For exact reproducibility, we are using CUDA version 12.0, driver version 525.85.12, on a A100 GPU.
- Installation: Python version 3.9.19, and the Rust toolchain version 1.79.0.
- Installation: We use the version of Santacoder that was released on December 20, 2022.
- Installation: 1. Install everything in requirements.txt.
- Installation: 2. Run maturin develop --release in your virtual environment.
- Installation: - Note that IDEs sometimes have trouble with automatic code completion for this.
- Installation: As long as you get the message Installed incremental_parsing_rust-0.1.0, the library is installed in the virtual environment.
- Installation: 3. Edit scripts/constrained_generation_{random/nice}_cuts.sh so that results_path is an absolute path.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/incremental-parsing/blob/main/README.md
- README SHA: 7078965c04905ea06459e10b1e32345ca4c4aee1
- Manifests: Cargo.toml, pyproject.toml, requirements.txt
- Sampled source files: src/lib.rs, src/bridge.rs, src/bridge/bnf.rs, src/bridge/charts.rs
- Git tree state: captured
- Evidence fingerprint: 36e7f1f532954f611b29ba062e68e3916a1183759a856e29e86235a2ad278d66

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
