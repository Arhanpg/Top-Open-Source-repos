# NVIDIA/cheminformatics

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/cheminformatics
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:32:41+00:00

## Project purpose

---

## Why this project is used

Facilitates searching, screening, and organizing large chemical databases

## Core features

- Cluster molecules from ChEMBL using the embedding generated from Morgan Fingerprints --> PCA --> UMAP: Cluster molecules from ChEMBL using the embedding generated from Morgan Fingerprints --> PCA --> UMAP
  - Evidence: README.md#Features
- Ability to color the clustered molecules based on molecular properties: Ability to color the clustered molecules based on molecular properties
  - Evidence: README.md#Features
- Ability to recluster on user selected subsets of molecules or specific clusters: Ability to recluster on user selected subsets of molecules or specific clusters
  - Evidence: README.md#Features
- Designate and track molecules of interest during the analysis: Designate and track molecules of interest during the analysis
  - Evidence: README.md#Features
- Generate new molecules by linearly interpolating the latent space between two selected molecules or sampling arround a selected molecule: Generate new molecules by linearly interpolating the latent space between two selected molecules or sampling arround a selected molecule
  - Evidence: README.md#Features
- Export generated molecules in SDF format: Export generated molecules in SDF format
  - Evidence: README.md#Features

## Technology stack

- Languages: Jupyter Notebook, Python, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: autopep8, chembl_webresource_client, dash, dash_bootstrap_components, dash_core_components, dash_html_components, dask, dask_ml, distributed, flask-restplus, grpcio, hydra-core, jupyter-dash, locust, matplotlib, openpyxl, plotly, progressbar2, protobuf, pytest, sqlalchemy, tables, tabulate, tensorflow-gpu, umap-learn, waitress
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: ci/checks/changelog.sh, ci/checks/check_copyright.py, ci/checks/style.sh, ci/commons/common.sh

## Setup and usage

- Getting Started: Please install NGC CLI from https://ngc.nvidia.com/setup/installers/cli. And obtain a NGC Key from https://ngc.nvidia.com/setup/api-key.
- Getting Started: Once your environment is setup, the following commands should be all you need.
- Getting Started: Build your container:
- Getting Started: Download the ChEMBL database (version 27):
- Getting Started: Launch the interactive ChEMBL exploration tool:
- Getting Started: -h, --help show this help message and exit
- Getting Started: -b, --benchmark Execute for benchmark
- Getting Started: -p PCA_COMPS, --pca_comps PCA_COMPS

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/cheminformatics/blob/master/README.md
- README SHA: 8e92f69a9fee47a5179ce86f3d7a88e68dccb657
- Manifests: common/requirements.txt, common/setup.py, cuchem/requirements.txt, setup/triton/Dockerfile
- Sampled source files: ci/checks/changelog.sh, ci/checks/check_copyright.py, ci/checks/style.sh, ci/commons/common.sh
- Git tree state: captured
- Evidence fingerprint: 3bc2489078cd335086111d8fb89c14b432ac62f6775087f70bc459694b43a67e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
