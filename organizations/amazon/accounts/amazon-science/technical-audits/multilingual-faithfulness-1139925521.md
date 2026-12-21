# amazon-science/multilingual-faithfulness

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/multilingual-faithfulness
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-21T11:02:29+00:00

## Project purpose

A framework for generating synthetic multilingual data to train faithfulness judges for text summarization.

## Why this project is used

A framework for generating synthetic multilingual data to train faithfulness judges for text summarization.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: datasets, hydra-core, omegaconf
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/__init__.py, src/corrupt.py, src/data_loader.py, src/gen_data.py

## Setup and usage

- Installation: Scripts run inside the official vLLM Docker container, which bundles compatible versions of vLLM, PyTorch, and Transformers.
- Installation: docker pull vllm/vllm-openai:latest
- Installation: Additional Python dependencies (installed inside the container):
- Installation: pip install hydra-core omegaconf datasets
- Usage: All scripts should be run inside the vLLM Docker container:
- Usage: docker run --gpus all --rm \
- Usage: -v /path/to/repo:/workspace \
- Usage: -v ~/.cache/huggingface:/root/.cache/huggingface \

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/multilingual-faithfulness/blob/main/README.md
- README SHA: f5b05b57ad2b05d8175b0a63415cbc94f258b5be
- Manifests: requirements.txt
- Sampled source files: src/__init__.py, src/corrupt.py, src/data_loader.py, src/gen_data.py
- Git tree state: captured
- Evidence fingerprint: 0d9309f55f641aa4aaa8c6a71d142a07b1a63302cd140d48db0286050d2e395b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
