# microsoft/mutransformers

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/mutransformers](https://github.com/microsoft/mutransformers)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/mutransformers/blob/main/README.md)
- README blob SHA: 2409dc27a5783212b2ca2a17beae4082979c8acd
- README bytes captured: 5128
- README truncated at capture limit: False
- Repository ID: 467319000
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

some common Huggingface transformers in maximal update parametrization (µP)

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T13:33:46+00:00

### Short excerpt (up to 300 words)

> Go to this project

### README headings

- muTransformers
- Installation
- Injecting muP into Existing Transformers
- Coord Check
- Basic Usage of Models
- define a base model
- define a delta models where we vary all "widths" we want to vary
- define a base shape object based on comparing delta_model against base_model
- define target model
- set base shapes
- you can alternatively load base shape from file
- set_base_shapes(target_model, 'bert256.bsh')
- re-initialize
- make sure to use mup optimizers for training
- train
- Contributing
- Trademarks

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Installation

> Go to this project

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Jupyter Notebook | 1,676,335 |
| Python | 489,201 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: mup, numpy, pandas, pyyaml, seaborn, torch, torchvision, transformers
- setup.py (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 88
- Forks at capture: 11
- Last updated: 2026-07-22T16:17:12Z
- Last pushed: 2022-03-14T08:30:39Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/mutransformers)
- [README](https://github.com/microsoft/mutransformers/blob/main/README.md)
- [Issues](https://github.com/microsoft/mutransformers/issues)
- [Releases](https://github.com/microsoft/mutransformers/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
