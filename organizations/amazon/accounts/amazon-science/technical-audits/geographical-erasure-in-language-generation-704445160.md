# amazon-science/geographical-erasure-in-language-generation

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/geographical-erasure-in-language-generation
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:23:02+00:00

## Project purpose

This repository contains code to reproduce the results from Geographical Erasure in Language Generation by Schwöbel et al., from EMNLP 2023 Findings. The goal of this work is to study and operationalise a form of geographical erasure, wherein language models underpredict certain countries.

## Why this project is used

Code accompanying 'Geographical Erasure in Language Generation', EMNLP '23 Findings.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: matplotlib, pandas, pickle5, pytest, scipy, torch-scatter, torchvision, tqdm, transformers
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: geographical_erasure/__init__.py, geographical_erasure/data_utils.py, geographical_erasure/distribution_model.py, geographical_erasure/experiment_utils.py

## Setup and usage

- Installation: The package is developed under python 3.9 using torch 1.13.1.
- Installation: To install the package you can create a conda environment via conda create -n geographical_erasure_env python=3.9. Activate the environment and pip install torch==1.13.1.
- Installation: Then clone this repository and install the requirements as pip install -r requirements.txt. Lastly, install the package itself by running pip install -e . from within the folder.
- 2. Library usage: The core functionalities to probe language models live in geographical_erasure.probe_lm.py. The code in this file is optimised for interpretability, not speed. For example, compute_population_probs computes $p$(country |prompt) for each candidate country using a for-loop.
- 2. Library usage: A batched, GPU-optimsed implementation of the same functions can be found in distribution_model.py and prompt_dataset.py.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/geographical-erasure-in-language-generation/blob/main/README.md
- README SHA: 41d330ea8ccfea44a8a6ecda522b7a9d024ae6ee
- Manifests: requirements.txt, setup.py
- Sampled source files: geographical_erasure/__init__.py, geographical_erasure/data_utils.py, geographical_erasure/distribution_model.py, geographical_erasure/experiment_utils.py
- Git tree state: captured
- Evidence fingerprint: 2580ae9bd64e99854a230a7cd77ff09cb15235450fada3874944becd260bfbb4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
