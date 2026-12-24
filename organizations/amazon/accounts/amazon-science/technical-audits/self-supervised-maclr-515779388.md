# amazon-science/self-supervised-maclr

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/self-supervised-maclr
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:51:22+00:00

## Project purpose

> **MaCLR: Motion-aware Contrastive Learning of Representations for Videos**, > Fanyi Xiao, Joseph Tighe, Davide Modolo

## Why this project is used

> **MaCLR: Motion-aware Contrastive Learning of Representations for Videos**, > Fanyi Xiao, Joseph Tighe, Davide Modolo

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

Architecture is not interpreted in evidence-only mode. Sampled source files: setup.py, slowfast/__init__.py, slowfast/config/__init__.py, slowfast/config/custom_config.py

## Setup and usage

- Installation: - Create the python environment: virtualenv -p python3 maclr and activate the environment with source /PATH/TO/ENV/maclr/bin/activate
- Installation: - Install all dependencies:
- Installation: pip install torch==1.7.0+cu101 torchvision==0.8.1+cu101 torchaudio==0.7.0 -f https://download.pytorch.org/whl/torch_stable.html
- Installation: pip install fvcore simplejson av psutil opencv-python tensorboard moviepy indexed kornia==0.5.7 matplotlib librosa einops timm
- Installation: - Navigate to code directory and install the repo with python setup.py develop

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-science/self-supervised-maclr/blob/main/README.md
- README SHA: 6fe69b20d65c96a05651d9bd3a44d70ff0e7c3c7
- Manifests: setup.py
- Sampled source files: setup.py, slowfast/__init__.py, slowfast/config/__init__.py, slowfast/config/custom_config.py
- Git tree state: captured
- Evidence fingerprint: 45154bc31bd6737228a3a22bde750e8852787a8c23a9f6faacaf4e7f9c3d378d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
