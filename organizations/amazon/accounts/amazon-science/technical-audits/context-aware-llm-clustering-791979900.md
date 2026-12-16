# amazon-science/context-aware-llm-clustering

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/context-aware-llm-clustering
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-16T22:07:55+00:00

## Project purpose

1. Download Amazon reviews datasets from https://jmcauley.ucsd.edu/data/amazon/links.html and preprocess them following this paper https://dl.acm.org/doi/10.1145/3580305.3599519. Place the preprocessed datasets under data/ 1. Setup the python environment using the commands given below. 1. Run prompt_llm.py to gather LLM_c's clusterings for Amazon reviews datasets. Then, run parse_clusters.py to parse the outputs. 1. Run preprocess.py to create two files for each dataset: idx2text.json and clusterings.json 1. Run main.py for clustering using the commands given below.

## Why this project is used

1. Download Amazon reviews datasets from https://jmcauley.ucsd.edu/data/amazon/links.html and preprocess them following this paper https://dl.acm.org/doi/10.1145/3580305.3599519. Place the preprocessed datasets under data/ 1. Setup the python environment using the commands given below. 1. Run prompt_llm.py to gather LLM_c's clusterings for Amazon reviews datasets. Then, run parse_clusters.py to parse the outputs. 1. Run preprocess.py to create two files for each dataset: idx2text.json and clusterings.json 1. Run main.py for clustering using the commands given below.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main.py, src/dataset.py, src/evaluate_cluster.py, src/modeling_sparset5.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-science/context-aware-llm-clustering/blob/main/README.md
- README SHA: b1327b7be0c7095d7fd14b03d9a75f414b4b1aca
- Manifests: none
- Sampled source files: src/main.py, src/dataset.py, src/evaluate_cluster.py, src/modeling_sparset5.py
- Git tree state: captured
- Evidence fingerprint: 6d6dd752f5031c1228b2f7b8bc9cf8f1762c6039f219bf8b4da2d9e33df55294

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
