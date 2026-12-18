# amazon-science/eideticnet-training

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/eideticnet-training
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T08:52:16+00:00

## Project purpose

EideticNet is a PyTorch-based framework for training neural networks that can learn multiple tasks sequentially without (catastrophic) forgetting. It accomplishes this through iterative pruning, selective deletion of synaptic connections on a task-specific basis, and parameter freezing. The available pruning methods are Taylor expansion-based pruning, Lp-norm weight magnitude pruning, and random pruning.

## Why this project is used

EideticNet is a PyTorch-based framework for training neural networks that can learn multiple tasks sequentially without (catastrophic) forgetting. It accomplishes this through iterative pruning, selective deletion of synaptic connections on a task-specific basis, and parameter freezing. The available pruning methods are Taylor expansion-based pruning, Lp-norm weight magnitude pruning, and random pruning.

## Core features

- For each task on which a network is trained, accuracy is preserved perfectly.: For each task on which a network is trained, accuracy is preserved perfectly.
  - Evidence: README.md#Features
- Functions for propagating sparsity induced by pruning to subsequent layers.: Functions for propagating sparsity induced by pruning to subsequent layers.
  - Evidence: README.md#Features
- Forward transfer is configurable. When forward transfer is enabled, the features learned during training of previous tasks are available to (the subsequent laye: Forward transfer is configurable. When forward transfer is enabled, the features learned during training of previous tasks are available to (the subsequent layers of) subsequent ones. When forward transfer is disabled, each task occupies its own disjoint subnetwork.
  - Evidence: README.md#Features
- Batch normalization parameters are preserved for each task.: Batch normalization parameters are preserved for each task.
  - Evidence: README.md#Features

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: eideticnet_training/__init__.py, eideticnet_training/core.py, eideticnet_training/expand.py, eideticnet_training/networks.py

## Setup and usage

- Installation: 1. Install the package:
- Installation: 2. Install required dependencies:
- Installation: pip install torch torchmetrics torchvision
- Installation: Note that the command for installing PyTorch may vary depending on your environment.
- Basic Usage: 1. Define your network by inheriting from EideticNetwork:
- Basic Usage: from eideticnet_training.networks import EideticNetwork
- Basic Usage: class MyNetwork(EideticNetwork):
- Basic Usage: # Define network layers

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-science/eideticnet-training/blob/main/README.md
- README SHA: dbb910081d52e87f9d2eaee03eb75991bdfb214b
- Manifests: pyproject.toml, setup.py
- Sampled source files: eideticnet_training/__init__.py, eideticnet_training/core.py, eideticnet_training/expand.py, eideticnet_training/networks.py
- Git tree state: captured
- Evidence fingerprint: a5211038a02aa0b652739c532249166b63747dfa30332a35090dc7ad668a1fdd

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
