# amazon-science/confusion-to-clarity

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/confusion-to-clarity
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-16T22:04:27+00:00

## Project purpose

Amazon

## Why this project is used

From Confusion to Clarity: Confusion-Aware Retrieval and Knowledge Injection for Text Classification

## Core features

- **No training.** The classifier LLM stays frozen. Only an offline knowledge base, built from the: **No training.** The classifier LLM stays frozen. Only an offline knowledge base, built from the
  - Evidence: README.md#Highlights
- **Confusion partners** guarantee that both labels of a frequently confused pair reach the LLM: **Confusion partners** guarantee that both labels of a frequently confused pair reach the LLM
  - Evidence: README.md#Highlights
- **Pairwise rules** give the LLM the domain-specific signal it needs to separate those labels.: **Pairwise rules** give the LLM the domain-specific signal it needs to separate those labels.
  - Evidence: README.md#Highlights
- **One command** reproduces the pipeline per dataset (scripts/reproduce.sh). Amazon Bedrock and: **One command** reproduces the pipeline per dataset (scripts/reproduce.sh). Amazon Bedrock and
  - Evidence: README.md#Highlights

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, datasets, hydra-core, numpy, omegaconf, openpyxl, requests, sentence-transformers, tqdm
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/__init__.py, src/classifier.py, src/data_loader.py, src/embeddings.py

## Setup and usage

- Quick start: Reproduce the full pipeline and the ablation ladder for one dataset. Steps whose output already
- Quick start: exists are skipped, so the script can be re-run after an interruption.
- Quick start: bash scripts/reproduce.sh flipkart # or: wos | ledgar
- Quick start: Step-by-step commands
- Quick start: python scripts/convert_dataset.py --config-name flipkart # 1. raw -> splits + labels.json
- Quick start: python scripts/generate_descriptions.py --config-name flipkart # 2. LLM label descriptions
- Quick start: python scripts/compute_embeddings.py dataset=flipkart # 3. label embeddings

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-science/confusion-to-clarity/blob/main/README.md
- README SHA: 4af9a9b1427df1ce6178b8563c703f9f22f0fdec
- Manifests: pyproject.toml
- Sampled source files: src/classifier.py, src/data_loader.py, src/embeddings.py
- Git tree state: captured
- Evidence fingerprint: 020174781bc81433b1551ad1ef8ac74f8dd65fccd5bdae7326ce7a95ae4ae370

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
