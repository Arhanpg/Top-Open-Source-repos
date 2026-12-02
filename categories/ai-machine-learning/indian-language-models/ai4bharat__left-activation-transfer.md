---
repository: AI4Bharat/LeFT-activation-transfer
url: https://github.com/AI4Bharat/LeFT-activation-transfer
category: ai-machine-learning
subcategory: indian-language-models
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, pyproject.toml, requirements.txt, LICENSE, result/artifact layout and test claims inspected
---

# AI4Bharat/LeFT-activation-transfer

**GitHub:** [https://github.com/AI4Bharat/LeFT-activation-transfer](https://github.com/AI4Bharat/LeFT-activation-transfer)  
**Category:** AI and machine learning / research methods (currently filed under Indian-language models in the source catalogue)  
**Default branch:** `master`  
**Audit status:** Manual static review of the paper implementation, package metadata, experiment protocol, artifacts and license. No reproduction run was performed.

## Technology stack

- **Language/runtime:** Python 3.9+.
- **Deep learning:** PyTorch 2.0+.
- **Numerical / configuration stack:** NumPy 1.24 to below 2, SciPy 1.10+, PyYAML.
- **Training dependencies:** TorchVision, Pillow, PyArrow below 17, Hugging Face Hub and Ninja.
- **Optional experiment tooling:** Hugging Face Datasets, Pandas, Matplotlib and Pytest.
- **GPU support:** Fused CUDA kernels can be JIT-compiled through `torch.utils.cpp_extension.load`; a pure-PyTorch path is also documented.
- **License:** MIT.

## Core features

- Implements LeFT (Learn, Freeze, Transfer): learn one globally shared activation function in a source network, freeze its parameters, then transfer the activation to independently initialized target networks.
- Implements FAct, a five-parameter truncated Fourier-series activation initialized from a GELU approximation.
- Transfers only the five activation coefficients; it does not transfer source-network weights.
- Includes four target architectures: ViT, Swin, LinViT and MLP-Mixer.
- Evaluates on Fashion-MNIST, CIFAR-10, CIFAR-100 and Food-101, comparing FAct with ten other activation choices.
- Provides extraction, installation, frozen-parameter and weight-independence verification helpers.
- Includes dataset preparation, training scripts, per-seed results tables, a coefficient artifact, experiment configurations and tests.
- README says `pytest -q` runs 55 tests, with five tests requiring a GPU and skipping when unavailable.

## Reported research result

The README reports that FAct achieved the highest mean test accuracy among eleven activation choices in 15 of 16 architecture–dataset combinations, with improvements up to 1.71 percentage points. These are results reported by the repository/paper implementation; they were not independently reproduced in this audit.

## Why and how it is useful

LeFT is useful as a research implementation for studying whether a learned nonlinear activation function can be reused across different network architectures independently of the original source model weights. The transfer protocol and verification routines may be useful to researchers investigating reusable components, architecture transfer and controlled comparisons of activation functions.

## Evidence and verification status

- [Upstream README](https://github.com/AI4Bharat/LeFT-activation-transfer/blob/master/README.md)
- [Package metadata](https://github.com/AI4Bharat/LeFT-activation-transfer/blob/master/pyproject.toml)
- [Requirements](https://github.com/AI4Bharat/LeFT-activation-transfer/blob/master/requirements.txt)
- [LICENSE](https://github.com/AI4Bharat/LeFT-activation-transfer/blob/master/LICENSE)
- Verified: method description, FAct parameterization, target architectures/datasets, declared dependencies, training/transfer commands, artifact locations and MIT license.
- **Taxonomy note:** Despite the source catalogue placing this under “Indian-language models,” the repository implements a general computer-vision/architecture research method; it is not an Indic-language model, corpus or NLP toolkit. The dossier keeps the existing path to preserve catalogue references.
- **Data note:** The README states that raw datasets are not redistributed in this repository and are fetched from official sources.
- Not verified: numerical reproduction, the paper's reported accuracy improvements, CUDA kernel parity, test pass status or external dataset availability.
