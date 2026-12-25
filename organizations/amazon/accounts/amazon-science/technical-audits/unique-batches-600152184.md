# amazon-science/unique-batches

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/unique-batches
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:22:05+00:00

## Project purpose

This package contains the code to implement and test a new approach to model training. Its goal is to reduce the training time while keeping the final accuracy on par. We do these by taking advantage (reducing) data redundancy. We defined it Unique Batches because we deduplicate the data on a batch level and not on the entire dataset, keeping the model learning trajectory very close to the full dataset one.

## Why this project is used

This package contains the code to implement and test a new approach to model training. Its goal is to reduce the training time while keeping the final accuracy on par. We do these by taking advantage (reducing) data redundancy. We defined it Unique Batches because we deduplicate the data on a batch level and not on the entire dataset, keeping the model learning trajectory very close to the full dataset one.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: huggingface-hub, hydra-core, numpy, pandas, pytorch-lightning, pyyaml, scikit-learn, torch, torchmetrics, tqdm, transformers, wandb
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: scripts/main.py, src/unique_batches/configuration.py, src/unique_batches/constants.py, src/unique_batches/data/__init__.py

## Setup and usage

- Installation: A Linux environment is suggested. UniqueBatches dependencies are listed in the requirements file.
- Installation: You can easily install the package by creating a virtual environment (or conda environment), and then running
- Installation: in the root folder of the project.
- Usage: Training and evaluation of models and deduplicators can be started by running
- Usage: python3 scripts/main.py
- Usage: from the root folder of the project.
- Usage: We use Hydra to maintain multiple configurations leading to reproducible experimental results.
- Usage: These are kept in the configs/ folder, and by default the one specified in the defaults.yaml config will be run, but everything can be overridden via the CLI.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/unique-batches/blob/main/README.md
- README SHA: 9eea5e26179632a5a4182b53882aad0996ffe62f
- Manifests: requirements.txt, setup.py, docs/Makefile
- Sampled source files: scripts/main.py, src/unique_batches/configuration.py, src/unique_batches/constants.py, src/unique_batches/data/__init__.py
- Git tree state: captured
- Evidence fingerprint: 8543e5f4d7c933ce55eeeecbc4e529f4738df9fccaad80f7fdf6d530b334b204

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
