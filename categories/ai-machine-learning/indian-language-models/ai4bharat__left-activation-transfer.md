---
repository: AI4Bharat/LeFT-activation-transfer
url: https://github.com/AI4Bharat/LeFT-activation-transfer
category: ai-machine-learning
subcategory: indian-language-models
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: preliminary_readme_review
---

# AI4Bharat/LeFT-activation-transfer

**Repository:** [AI4Bharat/LeFT-activation-transfer](https://github.com/AI4Bharat/LeFT-activation-transfer)  
**Category:** ai-machine-learning / indian-language-models  
**Source:** Batch 1 discovery queue (unaudited before this pass).  
**Dossier status:** Preliminary README review; no manifest or source-file audit performed.

## What it does

**LeFT learns a globally shared activation function inside a source network, freezes it, and transfers it to independently initialized target networks without transferring any source-network weights.** FAct, a five-parameter truncated Fourier series, is the first activation function implemented in the framework. A single activation function is learned jointly with a depth-6, approximately 3M-parameter ViT on ImageNet-1K and subsequently frozen and transferred to four independently initialized target architectures, where it serves as a fixed activation with no additional trainable parameters. Under a common training configuration, FAct achieves the highest mean test accuracy among eleven activation choices in **15 of 16** architecture–dataset combinations, with improvements of up to **1.71** percentage points.

## Core features

- **LeFT: Learn, Freeze, and Transfer an Activation Function Across Architectures** (README section; details need a deeper pass)
- **Methodology** (README section; details need a deeper pass)
- **FAct** (README section; details need a deeper pass)
- **Architecture support** (README section; details need a deeper pass)
- **Installation** (README section; details need a deeper pass)
- **alternatively: conda env create -f environment.yml && conda activate left** (README section; details need a deeper pass)
- **Dataset preparation** (README section; details need a deeper pass)
- **Training** (README section; details need a deeper pass)
- **Transfer** (README section; details need a deeper pass)
- **Evaluation** (README section; details need a deeper pass)
- **Pretrained artifacts** (README section; details need a deeper pass)
- **Layout** (README section; details need a deeper pass)
- **License** (README section; details need a deeper pass)

## Technology stack

- Technologies/frameworks mentioned by README: PyTorch, Python, CUDA.
- This is a keyword extraction, not confirmation that every mentioned technology is a direct dependency or production runtime.

## Why / how it is useful

A potential use is supported by the README purpose and feature sections above. Evaluate suitability against the intended workload, license, maintenance status and deployment model before adopting it.

## README evidence

- README path: [README.md](https://github.com/AI4Bharat/LeFT-activation-transfer/blob/HEAD/README.md)
- README length retrieved: 9212 characters
- Section headings sampled: LeFT: Learn, Freeze, and Transfer an Activation Function Across Architectures; Methodology; FAct; Architecture support; Installation; alternatively: conda env create -f environment.yml && conda activate left; Dataset preparation; Training; Transfer; Evaluation

## Verification boundary

Only the README was inspected. Build manifests, dependencies, source code, tests, releases, license text and security advisories were not independently reviewed.
