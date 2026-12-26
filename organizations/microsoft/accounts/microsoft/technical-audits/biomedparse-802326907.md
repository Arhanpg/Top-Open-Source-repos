# microsoft/BiomedParse

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/BiomedParse
- Default branch: v2
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T19:06:39+00:00

## Project purpose

[Notice] This is v2 of the BiomedParse model, with improved code and model architecture using BoltzFormer, supporting end-to-end 3D inference. Check v1 if you are looking for the original version.

## Why this project is used

BiomedParse: A Foundation Model for Joint Segmentation, Detection, and Recognition of Biomedical Objects Across Nine Modalities

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Jupyter Notebook, Cuda, C++, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: azure-ai-ml, azureml-acft-image-components, deepspeed, kornia, lightning, marshmallow, ninja, open-clip-torch, packaging, pandas, python-dotenv, scikit-learn, sentencepiece, setuptools, torch, torchaudio, torchvision
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/__init__.py, src/checkpoint_loaders/__init__.py, src/checkpoint_loaders/biomedparse_checkpoint_loader.py, src/CVPR25_text_eval.py

## Setup and usage

- Installation: git clone --branch v2 https://github.com/microsoft/BiomedParse.git
- Usage and License Notices: The model described in this repository is provided for research and development use only. The model is not intended for use in clinical decision-making or for any other clinical use, and the performance of the model for clinical use has not been established. You bear sole responsibility for any use of this model, including incorporation into any pr

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/BiomedParse/blob/v2/README.md
- README SHA: b92c869fb4fbcac9ab1757cdaf47699263b1d1e0
- Manifests: assets/requirements/requirements.txt, src/model/pixel_decoder/ops/setup.py
- Sampled source files: src/checkpoint_loaders/biomedparse_checkpoint_loader.py, src/CVPR25_text_eval.py
- Git tree state: captured
- Evidence fingerprint: 6e534485363221db530670b047e2d31b3920df1638079f4707c82c0e4ae31d2b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
