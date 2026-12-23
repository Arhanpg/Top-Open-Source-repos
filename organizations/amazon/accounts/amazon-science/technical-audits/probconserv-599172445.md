# amazon-science/probconserv

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/probconserv
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T09:13:23+00:00

## Project purpose

Derek Hansen, Danielle C. Maddix, Shima Alizadeh, Gaurav Gupta, Michael W. Mahoney \ **Learning Physical Models that Can Respect Conservation Laws** \ Proceedings of the 40th International Conference on Machine Learning (ICML), PMLR. 202:12469-12510, 2023.

## Why this project is used

Datasets and code for results presented in the ProbConserv paper

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: black, einops, flake8, hydra-core, icontract, joblib, matplotlib, mypy, notebook, numpy, patchworklib, plotnine, pykalman, pylint, pytest, pytest-cov, pytorch-lightning, qpsolvers, scipy, torch, wemake-python-styleguide
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: deep_pdes/__init__.py, deep_pdes/attentive_neural_process/anp.py, deep_pdes/attentive_neural_process/module.py, deep_pdes/attentive_neural_process/probconserv.py

## Setup and usage

- Installation: This project uses poetry to manage dependencies.
- Installation: From the root directory:
- Installation: Some of the plots require certain LaTeX packages are present. On Ubuntu, these are
- Installation: sudo apt install cm-super dvipng texlive-latex-extra texlive-fonts-recommended
- Installation: You can then use poetry run followed by a command, or poetry shell to open a shell with the correct virtual environment.
- Installation: The code for this project is located in the deep_pdes folder. It consists of two libraries, attentive_neural_process and datasets, that comprise the models and datasets respectively.
- Installation: These libraries are imported by the scripts in experiments that configure and run the specific case studies explored in the ProbConserv paper.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-science/probconserv/blob/main/README.md
- README SHA: 838f5ab47460e228a9782bba1087610b1aaab4ae
- Manifests: pyproject.toml
- Sampled source files: deep_pdes/attentive_neural_process/anp.py, deep_pdes/attentive_neural_process/module.py, deep_pdes/attentive_neural_process/probconserv.py
- Git tree state: captured
- Evidence fingerprint: 74de6d6eb68f68fc92a15f5ae0c5f0396cae38283d2b89db0beb6d737fed0ee1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
