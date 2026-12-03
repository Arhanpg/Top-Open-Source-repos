# microsoft/foldingdiff

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/foldingdiff](https://github.com/microsoft/foldingdiff)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/foldingdiff/blob/main/README.md)
- README blob SHA: 1b8e7e27d9d59fb5bc9088792592cdde72ec9ec8
- README bytes captured: 11926
- README truncated at capture limit: False
- Repository ID: 509133407
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Diffusion models of protein structure; trigonometry and attention are all you need!

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-03T11:36:50+00:00

### Short excerpt (up to 300 words)

> To install, clone this One way to evaluate

### README headings

- foldingdiff - Diffusion model for protein backbone generation
- Installation
- Downloading data
- Download the CATH dataset
- Training models
- Pre-trained models
- Load the model (files will be cached for future calls)
- Load dataset
- As part of loading, we try to compute internal angles in parallel. This may
- throw warnings like the following; this is normal.
- WARNING:root:Illegal values for omega in /home/*/projects/foldingdiff-main/data/cath/dompdb/2ebqA00 -- skipping
- After computing these once, the results are saved in a .pkl file under the
- foldingdiff source directory for faster loading in future calls.
- Forward pass
- Sampling protein backbones
- To sample 10 backbones per length ranging from [50, 128) with a batch size of 512 - reproduces results in our manuscript
- Maximum training similarity TM scores
- Visualizing diffusion "folding" process
- Evaluating designability of generated backbones
- Inverse folding
- ESM-IF1
- ProteinMPNN
- Structural prediction
- OmegaFold
- Fold each fasta, spreading the work over GPUs 0 and 1, outputs to omegafold_predictions folder
- AlphaFold2
- Tests

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Installation

> To install, clone this

### Architecture and design: Evaluating designability of generated backbones

> One way to evaluate

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Jupyter Notebook | 12,992,560 |
| Python | 358,445 |
| Shell | 1,201 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- requirements.txt (capture: captured) — dependency clues: astropy, biotite, gitpython, huggingface_hub, mpl-scatter-density, numpy, pandas, pytorch-lightning, requests, scikit-learn, scipy, seaborn, torch, transformers
- setup.py (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 568
- Forks at capture: 76
- Last updated: 2026-09-17T21:08:37Z
- Last pushed: 2026-11-16T14:57:10Z
- Topics: diffusion, diffusion-models, protein, protein-structure-generation, proteins, transformer

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/foldingdiff)
- [README](https://github.com/microsoft/foldingdiff/blob/main/README.md)
- [Issues](https://github.com/microsoft/foldingdiff/issues)
- [Releases](https://github.com/microsoft/foldingdiff/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
