# aws/sagemaker-hyperpod-checkpointless-training

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/sagemaker-hyperpod-checkpointless-training
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:41:52+00:00

## Project purpose

Checkpointless training on Amazon SageMaker HyperPod eliminates disruptive checkpoint-restart cycles, maintaining forward training momentum despite failures, reducing recovery time from hours to minutes.

## Why this project is used

Checkpointless training on Amazon SageMaker HyperPod eliminates disruptive checkpoint-restart cycles, maintaining forward training momentum despite failures, reducing recovery time from hours to minutes.

## Core features

- **In-Process Recovery**: Recover from node failures in minutes without losing training progress by using redundant model copies stored in GPU memory: **In-Process Recovery**: Recover from node failures in minutes without losing training progress by using redundant model copies stored in GPU memory
  - Evidence: README.md#Key Features
- **Fast Initialization**: Accelerate training restarts by bypassing expensive communication (NCCL/Gloo) setup processes: **Fast Initialization**: Accelerate training restarts by bypassing expensive communication (NCCL/Gloo) setup processes
  - Evidence: README.md#Key Features
- **Smart Data Caching**: Pre-load and cache training data batches to eliminate delays when resuming training after failures: **Smart Data Caching**: Pre-load and cache training data batches to eliminate delays when resuming training after failures
  - Evidence: README.md#Key Features
- **Built-in Redundancy**: Leverage distributed optimizer instances for checkpointless recovery: **Built-in Redundancy**: Leverage distributed optimizer instances for checkpointless recovery
  - Evidence: README.md#Key Features
- **NeMo Integration**: Works seamlessly with PyTorch Lightning and NVIDIA NeMo toolkit for large language model training: **NeMo Integration**: Works seamlessly with PyTorch Lightning and NVIDIA NeMo toolkit for large language model training
  - Evidence: README.md#Key Features

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: absl-py, aiohappyeyeballs, aiohttp, aiosignal, annotated-doc, annotated-types, antlr4-python3-runtime, anyio, asttokens, attrs, boto3, botocore, build, cachetools, certifi, cffi, charset-normalizer, click, cloudpickle, contourpy, coverage, cryptography, cycler, decorator, einops, executing, fastapi, fiddle, filelock, fonttools, frozenlist, fsspec, graphviz, grpcio, h11, hatchling, hf-xet, httptools, huggingface-hub, hydra-core, hyperpod-elastic-agent, idna, iniconfig, ipython, ipython-pygments-lexers, jedi, jinja2, jmespath, joblib, kiwisolver, libcst, lightning, lightning-utilities, llvmlite, markdown, markupsafe, matplotlib, matplotlib-inline, megatron-core, mpmath, multidict, nemo-toolkit, networkx, numba, numpy, objprint, omegaconf, onnx, packaging, parso, pathlib-abc, pathspec, pexpect, pillow, pip, pluggy, prompt-toolkit, propcache, protobuf, psutil, ptyprocess, pure-eval, pyarrow, pycparser, pydantic, pydantic-core, pygments, pyparsing, pyproject-hooks, pytest, pytest-cov, python-dateutil, python-dotenv, pytorch-lightning, pyyaml, regex, requests, ruamel-yaml, ruamel-yaml-clib, s3transfer, torch
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/hyperpod_checkpointless_training/__init__.py, src/hyperpod_checkpointless_training/__version__.py, src/hyperpod_checkpointless_training/dataloader/__init__.py, src/hyperpod_checkpointless_training/dataloader/batch_hashing.py

## Setup and usage

- Getting Started Examples: | Model | Method | Size | Nodes | Instance | Accelerator | Recipe | Script |
- Getting Started Examples: |-------|--------|------|-------|----------|-------------|--------|--------|
- Getting Started Examples: | GPT OSS | Full finetune example | 120b | 16 | p5.48xlarge | GPU H100 | link | link |
- Getting Started Examples: | GPT OSS | LoRA-example | 120b | 2 | p5.48xlarge | GPU H100 | link | link |
- Getting Started Examples: | Llama3 | Pretrain example | 70b | 16 | p5.48xlarge | GPU H100 | link | link |
- Getting Started Examples: | Llama3 | LoRA-example | 70b | 2 | p5.48xlarge | GPU H100 | link | link |

## Limitations and caveats

- Security: See CONTRIBUTING for more information.
- Security: **Note**: This repository is temporarily not accepting pull requests.

## Evidence and provenance

- README: https://github.com/aws/sagemaker-hyperpod-checkpointless-training/blob/main/README.md
- README SHA: 43caec2c74a230e6ef164f155c14036022f95b99
- Manifests: pyproject.toml, requirements.txt
- Sampled source files: src/hyperpod_checkpointless_training/__init__.py, src/hyperpod_checkpointless_training/__version__.py, src/hyperpod_checkpointless_training/dataloader/__init__.py, src/hyperpod_checkpointless_training/dataloader/batch_hashing.py
- Git tree state: captured
- Evidence fingerprint: a75e1ef68e767e1b09e0cfd56e1023e810121a079ee80710ace08b5b31ae1099

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
