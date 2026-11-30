# SAP-samples/agent-consistency-rsd

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/agent-consistency-rsd
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-30T15:58:55+00:00

## Project purpose

Paper Link: https://arxiv.org/abs/2610.33012

## Why this project is used

Train and evaluate Recursive Semantic Divergence (RSD), a learned metric for measuring behavioral consistency in LLM agents across independent execution trajectories.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: backoff, matplotlib, numpy, openai, pandas, python-dotenv, requests, scikit-learn, scipy, seaborn, torch, tqdm, transformers
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: analyze_distances.py, cohere_embed_v4.py, extract_trace.py, test.py

## Setup and usage

- Installation: git clone https://github.com/SAP-samples/agent-consistency-rsd
- Installation: cd agent-consistency-rsd
- Installation: pip install -r requirements.txt
- Installation: Set Azure OpenAI credentials in .env:
- Installation: AZURE_OPENAI_API_KEY=your-key-here
- Installation: AZURE_OPENAI_API_VERSION=2024-12-01-preview
- Installation: AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com/
- Installation: AZURE_OPENAI_DEPLOYMENT_NAME=gpt-4.1

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP-samples/agent-consistency-rsd/blob/main/README.md
- README SHA: b8cb3ee3d53bce5f419d88c4ec95e1c765d355c4
- Manifests: requirements.txt
- Sampled source files: analyze_distances.py, cohere_embed_v4.py, extract_trace.py, test.py
- Git tree state: captured
- Evidence fingerprint: 28d3163e01da4ca232f752c63418fc94aadf892adb83149fa7ea8335998d1d16

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
