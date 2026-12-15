# amazon-science/cas-cartridges-at-scale

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/cas-cartridges-at-scale
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-15T09:29:15+00:00

## Project purpose

Code for **Cartridges at Scale (CAS)**: training cartridges at scale. A cartridge distills a document into a reusable key-value (KV) cache, so the model answers from the cache instead of prefilling the document. A single cartridge for a whole collection does not scale, and cartridges trained in isolation do not compose. CAS trains one cartridge per document, jointly, with dynamic distractor mixing and a memory-efficient budget manager that rotates hundreds of per-document cartridges between GPU memory and disk. Each cartridge is trained by *self-study*: the model writes questions and answers about its document, and the cache is distilled to reproduce the model's answers with the document in context, at a chosen compression ratio.

## Why this project is used

Cartridges at Scale: Training Modular KV Caches over Large Document Collections

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: datasets, einops, natsort, numpy, openai, pandas, pyarrow, pydantic, pydrantic, requests, torch, tqdm, transformers
- Build/package tools: Docker build configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cartridges/__init__.py, cartridges/budget_manager.py, cartridges/cache.py, cartridges/clients/__init__.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Known limitations: - **Interrupted training restarts Adam for swapped-out cartridges.** With cartridge_budget below
- Known limitations: the number of cartridges, the optimizer state of cartridges held outside GPU memory is kept in
- Known limitations: --offload_dir and is not part of a checkpoint, so a resumed run restarts those cartridges'
- Known limitations: Adam moments from zero. Training is otherwise unaffected (parameters and the schedule resume
- Known limitations: normally). Avoid it by setting cartridge_budget to the number of cartridges when they fit.
- Known limitations: - **A preempted request loses its cartridge.** If vLLM runs out of KV-cache space it can preempt a
- Known limitations: running request and recompute it later; the connector injects a cartridge only when a request is
- Known limitations: first scheduled, so a resumed request would answer without it. Keep the server away from that

## Evidence and provenance

- README: https://github.com/amazon-science/cas-cartridges-at-scale/blob/main/README.md
- README SHA: b79d4847ead78a2d47863a659cc23de0728887db
- Manifests: Dockerfile, pyproject.toml
- Sampled source files: cartridges/__init__.py, cartridges/budget_manager.py, cartridges/cache.py
- Git tree state: captured
- Evidence fingerprint: 44cb58d2fb34f7f871e7ad6ef0bf3fed171c30aa2ff2b217cdc82f3be7cee4cf

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
