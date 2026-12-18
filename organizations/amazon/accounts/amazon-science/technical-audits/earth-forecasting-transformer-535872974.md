# amazon-science/earth-forecasting-transformer

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/earth-forecasting-transformer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T08:42:24+00:00

## Project purpose

By Zhihan Gao, Xingjian Shi, Hao Wang, Yi Zhu, Yuyang Wang, Mu Li, Dit-Yan Yeung.

## Why this project is used

Official implementation of Earthformer

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/earthformer/__init__.py, src/earthformer/baselines/__init__.py, src/earthformer/baselines/persistence.py, src/earthformer/config.py

## Setup and usage

- Installation: We recommend managing the environment through Anaconda.
- Installation: First, find out where CUDA is installed on your machine. It is usually under /usr/local/cuda or /opt/cuda.
- Installation: Next, check which version of CUDA you have installed on your machine:
- Installation: Then, create a new conda environment:
- Installation: conda create -n earthformer python=3.9
- Installation: conda activate earthformer
- Installation: Lastly, install dependencies. For example, if you have CUDA 11.6 installed under /usr/local/cuda, run:
- Installation: python3 -m pip install torch==1.12.1+cu116 torchvision==0.13.1+cu116 -f https://download.pytorch.org/whl/torch_stable.html

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/earth-forecasting-transformer/blob/main/README.md
- README SHA: fbb377c9f8f4e4ff890c23f5e171ad998dd43c8c
- Manifests: setup.py
- Sampled source files: src/earthformer/__init__.py, src/earthformer/baselines/persistence.py, src/earthformer/config.py
- Git tree state: captured
- Evidence fingerprint: 01dfcb126217e4ad3d6a32fde5ea935b2e32099af2e2613557bbd203dd3aa414

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
