# NVIDIA/NeMo-Retriever

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/NeMo-Retriever
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-10T12:58:03+00:00

## Project purpose

SPDX-FileCopyrightText: Copyright (c) 2024, NVIDIA CORPORATION & AFFILIATES. All rights reserved. SPDX-License-Identifier: Apache-2.0 -->

## Why this project is used

NeMo Retriever Library is a scalable, performance-oriented document content and metadata extraction microservice. NeMo Retriever Library uses specialized NVIDIA NIM microservices to find, contextualize, and extract text, tables, charts and images that you can use in downstream generative applications.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, JavaScript, Go Template, Jinja, Shell, Dockerfile, Standard ML, HTML, Jupyter Notebook
- Frameworks/libraries: Unknown / not established
- Dependency names: Pillow, PyStemmer, aiofiles, autodoc_pydantic, backoff, bm25s, click, datasets, debugpy, fastapi, fastmcp, ffmpeg-python, filelock, fsspec, httpx, huggingface-hub, jinja2, lancedb, langchain-nvidia-ai-endpoints, litellm, make, markitdown, mike, mkdocs, mkdocs-gen-files, mkdocs-include-dir-to-nav, mkdocs-jupyter, mkdocs-literate-nav, mkdocs-macros-plugin, mkdocs-material, mkdocs-minify-plugin, mkdocs-redirects, mkdocs-site-urls, mkdocstrings, myst-parser, nltk, numpy, nvidia-riva-client, nvidia-sphinx-theme, nvtx, opentelemetry-api, opentelemetry-exporter-otlp-proto-grpc, opentelemetry-sdk, pandas, pillow, prometheus-fastapi-instrumentator, pydantic, pylance, pymdown-extensions, pypdfium2, python-dotenv, python-multipart, pytrec_eval, pyyaml, ray, requests, rich, s3fs, sphinx, sphinx-markdown-builder, sphinx-rtd-theme, swagger-plugin-for-sphinx, tokenizers, torch, torchvision, tqdm, transformers, typer, universal-pathlib, urllib3, uvicorn, vidore-benchmark
- Build/package tools: Docker build configuration, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: nemo_retriever/src/nemo_retriever/__main__.py, nemo_retriever/src/nemo_retriever/cli/ingest/app.py, nemo_retriever/src/nemo_retriever/cli/main.py, nemo_retriever/src/nemo_retriever/cli/query/app.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Security Considerations: - NeMo Retriever Extraction doesn't generate any code that may require sandboxing.
- Security Considerations: - NeMo Retriever Extraction is shared as a reference and is provided "as is". The security in the production environment is the responsibility of the end users deploying it. When deploying in a production environment, please have security experts review any potential risks and threats; define the trust boundaries, implement logging and monitoring c
- Security Considerations: - A frontend that handles AuthN & AuthZ should be in place as missing AuthN & AuthZ could provide ungated access to customer models if directly exposed to e.g. the internet, resulting in either cost to the customer, resource exhaustion, or denial of service.
- Security Considerations: - NeMo Retriever Extraction doesn't require any privileged access to the system.
- Security Considerations: - The end users are responsible for ensuring the availability of their deployment.
- Security Considerations: - The end users are responsible for building the container images and keeping them up to date.
- Security Considerations: - The end users are responsible for ensuring that OSS packages used by the developer blueprint are current.
- Security Considerations: - The logs from nginx proxy, backend, and demo app are printed to standard out. They can include input prompts and output completions for development purposes. The end users are advised to handle logging securely and avoid information leakage for production use cases.

## Evidence and provenance

- README: https://github.com/NVIDIA/NeMo-Retriever/blob/main/README.md
- README SHA: 8d686a578f77fa199af130f71054068093803548
- Manifests: Dockerfile, .devcontainer/Dockerfile, docs/Makefile, docs/requirements.txt, nemo_retriever/pyproject.toml, retrieval-bench/pyproject.toml
- Sampled source files: nemo_retriever/src/nemo_retriever/__main__.py, nemo_retriever/src/nemo_retriever/cli/ingest/app.py, nemo_retriever/src/nemo_retriever/cli/main.py, nemo_retriever/src/nemo_retriever/cli/query/app.py
- Git tree state: captured
- Evidence fingerprint: dd9df517a22d3446b314b838b29ad3db870c21804e7372a7d441282a6bd74767

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
