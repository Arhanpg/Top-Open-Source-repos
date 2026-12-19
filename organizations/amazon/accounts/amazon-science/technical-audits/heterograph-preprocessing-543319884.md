# amazon-science/heterograph-preprocessing

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/heterograph-preprocessing
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T14:29:30+00:00

## Project purpose

Abstract ---- In recent times, the size of graphs used for training GNNs has exploded in size. A few years ago we were using datasets like Cora/Citeseer which have ~2000 nodes while the more recent OGB datasets have graphs ranging from a ~200k nodes to 100 million nodes. Training GNNs over such graphs requires a lot of development time, resources and memory. In this package, we take an input graph and sample nodes from this graph, such that we retain performance while training on the smaller graph, as compared to training over the entire graph. This allows developers to iterate over multiple models without wasting a lot of resources.

## Why this project is used

Abstract ---- In recent times, the size of graphs used for training GNNs has exploded in size. A few years ago we were using datasets like Cora/Citeseer which have ~2000 nodes while the more recent OGB datasets have graphs ranging from a ~200k nodes to 100 million nodes. Training GNNs over such graphs requires a lot of development time, resources and memory. In this package, we take an input graph and sample nodes from this graph, such that we retain performance while training on the smaller graph, as compared to training over the entire graph. This allows developers to iterate over multiple models without wasting a lot of resources.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: datasets/__init__.py, datasets/dataset.py, evaluators/__init__.py, evaluators/link_evaluator.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-science/heterograph-preprocessing/blob/main/README.md
- README SHA: 0afac3f11114d3e3ab8f7b1b43909134b47b00fb
- Manifests: none
- Sampled source files: datasets/__init__.py, datasets/dataset.py, evaluators/__init__.py, evaluators/link_evaluator.py
- Git tree state: captured
- Evidence fingerprint: e1c359cdc71bb30f77ef59b74185c64bcae39a74e678f63da415703b76402f90

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
