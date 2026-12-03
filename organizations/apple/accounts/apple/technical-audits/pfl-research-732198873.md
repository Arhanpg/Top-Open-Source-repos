# apple/pfl-research

- Company: Apple
- Account: apple
- Repository: https://github.com/apple/pfl-research
- Default branch: develop
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-03T14:23:40+00:00

## Project purpose

**Documentation website:** https://apple.github.io/pfl-research

## Why this project is used

Simulation framework for accelerating research in Private Federated Learning

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python, Shell, Dockerfile, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: awscli, datasets, dp-accounting, h5py, mlx, multiprocess, numpy, packaging, pfl, pillow, prv-accountant, scikit-learn, scipy, tensorflow, tensorflow-probability, torch, torchvision, tqdm, werkzeug, wheel, xgboost
- Build/package tools: Docker build configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: publications/pfl/fedml/cifar10/main.py, publications/pfl/flower/cifar10/main.py, publications/pfl/tff/cifar10/main.py, benchmarks/dataset/__init__.py

## Setup and usage

- Installation: Installation instructions can be found here.
- Installation: pfl is available on PyPI and a full installation be done with pip:
- Installation: pip install 'pfl[tf,pytorch,trees]'
- Getting started - tutorial notebooks: To try out pfl immediately without installation, we provide several colab notebooks for learning the different components in pfl hands-on.
- Getting started - tutorial notebooks: * [](https://colab.research.google.com/github/apple/pfl-research/blob/develop/tutorials/Introduction%20to%20Federated%20Learning%20with%20CIFAR10%20and%20TensorFlow.ipynb) Introduction to Federated Learning with CIFAR10 and TensorFlow.
- Getting started - tutorial notebooks: * [](https://colab.research.google.com/github/apple/pfl-research/blob/develop/tutorials/Introduction%20to%20PFL%20research%20with%20FLAIR.ipynb) Introduction to PFL research with FLAIR and PyTorch.
- Getting started - tutorial notebooks: * [](https://colab.research.google.com/github/apple/pfl-research/blob/develop/tutorials/Introduction%20to%20Differential%20Privacy%20with%20Federated%20Learning.ipynb) Introduction to Differential Privacy (DP) with Federated Learning.
- Getting started - tutorial notebooks: * [](https://colab.research.google.com/github/apple/pfl-research/blob/develop/tutorials/Creating%20Federated%20Dataset%20for%20PFL%20Experiment.ipynb) Creating Federated Dataset for PFL Experiment.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/apple/pfl-research/blob/develop/README.md
- README SHA: 5020d785eef46d872d3c4f2a5432eaae5addd98e
- Manifests: Dockerfile, Makefile, pyproject.toml, benchmarks/pyproject.toml, docs/Makefile
- Sampled source files: publications/pfl/fedml/cifar10/main.py, publications/pfl/flower/cifar10/main.py, publications/pfl/tff/cifar10/main.py
- Git tree state: captured
- Evidence fingerprint: e74f87159467d9efff47c3a9bed506d8b0a3866b3af36050e31a5db2e68ef867

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
