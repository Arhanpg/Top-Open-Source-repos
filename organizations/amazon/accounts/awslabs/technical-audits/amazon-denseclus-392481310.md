# awslabs/amazon-denseclus

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-denseclus
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T02:08:46+00:00

## Project purpose

DenseClus is a Python module for clustering mixed type data using UMAP and HDBSCAN. Allowing for both categorical and numerical data, DenseClus makes it possible to incorporate all features in clustering.

## Why this project is used

Clustering for mixed-type data

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: hdbscan, numba, numpy, pandas, scikit_learn, seaborn, umap_learn
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: denseclus/__init__.py, denseclus/__version__.py, denseclus/categorical.py, denseclus/DenseClus.py

## Setup and usage

- Installation: python3 -m pip install amazon-denseclus
- Quick Start: DenseClus requires a Panda's dataframe as input with both numerical and categorical columns.
- Quick Start: All preprocessing and extraction are done under the hood, just call fit and then retrieve the clusters!
- Quick Start: from denseclus import DenseClus
- Quick Start: from denseclus.utils import make_dataframe
- Quick Start: df = make_dataframe()
- Quick Start: scores = clf.evaluate()
- Advanced Usage: For advanced users, it's possible to select more fine-grained control of the underlying algorithms by passing

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-denseclus/blob/main/README.md
- README SHA: a5d63bbb94c95659adf0f6fdf403efd354dcc773
- Manifests: Makefile, pyproject.toml, requirements.txt, setup.py, docs/Makefile
- Sampled source files: denseclus/__init__.py, denseclus/__version__.py, denseclus/categorical.py, denseclus/DenseClus.py
- Git tree state: captured
- Evidence fingerprint: 6155474ec6ef0adc568ec8fcdc7de7b0a6b83f5f618983e243d12d31fe45bbcf

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
