# microsoft/BiomedParse

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/BiomedParse](https://github.com/microsoft/BiomedParse)
- Default branch: v2
- README: [Open upstream README](https://github.com/microsoft/BiomedParse/blob/v2/README.md)
- README blob SHA: b92c869fb4fbcac9ab1757cdaf47699263b1d1e0
- README bytes captured: 26598
- README truncated at capture limit: False
- Repository ID: 802326907
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

BiomedParse: A Foundation Model for Joint Segmentation, Detection, and Recognition of Biomedical Objects Across Nine Modalities

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-28T17:58:31+00:00

### Short excerpt (up to 300 words)

> git clone --branch v2

### README headings

- **BiomedParse**
- What's New in v2?
- News
- Installation
- Conda Environment Setup
- Model Weights
- Option 1: HuggingFace Hub
- Download the checkpoint file
- Option 2: Direct Download via Command Line
- Model Inference
- Inference 3D Examples
- Example image and prompt
- Inference 2D Images
- Multi-GPU Usage
- Training
- Inference
- Evaluation
- Fine-tuning
- Supported Tasks
- Running Inference with BiomedParse
- How to Run Inference
- Example Notebooks
- Model Setup
- Build model config
- Load model from pretrained weights
- Segmentation On Example Images
- RGB image input of shape (H, W, 3). Currently only batch size 1 is supported.
- text prompts querying objects in the image. Multiple ones can be provided.
- load ground truth mask
- prediction with ground truth mask

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Installation

> git clone --branch v2

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 435,534 |
| Jupyter Notebook | 212,298 |
| Cuda | 62,296 |
| C++ | 6,887 |
| Shell | 729 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- assets/requirements/requirements.txt (capture: captured) — dependency clues: azure-ai-ml, azureml-acft-image-components, deepspeed, kornia, lightning, marshmallow, ninja, open-clip-torch, packaging, pandas, python-dotenv, scikit-learn, sentencepiece, setuptools, torch, torchaudio, torchvision
- src/model/pixel_decoder/ops/setup.py (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 717
- Forks at capture: 105
- Last updated: 2026-11-14T01:09:39Z
- Last pushed: 2026-09-09T21:55:16Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/BiomedParse)
- [README](https://github.com/microsoft/BiomedParse/blob/v2/README.md)
- [Issues](https://github.com/microsoft/BiomedParse/issues)
- [Releases](https://github.com/microsoft/BiomedParse/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
