# microsoft/temporal_streaming_augmentations_for_imitation_learning

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/temporal_streaming_augmentations_for_imitation_learning](https://github.com/microsoft/temporal_streaming_augmentations_for_imitation_learning)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/temporal_streaming_augmentations_for_imitation_learning/blob/main/README.md)
- README blob SHA: 9ef1d718fb4308482a7ca400e96ec2e9f4bfbc92
- README bytes captured: 22563
- README truncated at capture limit: False
- Repository ID: 1244976978
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

About Accompanying code for "Augmentations for Robust and Efficient Imitation Learning in Streamed Video Games" CoG 2026 publication

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T22:42:12+00:00

### Short excerpt (up to 300 words)

> Rows: Original, Standard (per-frame) temporal_augmentations/ ├── __init__.py #

### README headings

- Temporal Video Augmentations
- Licensing
- Augmentation Examples
- Installation
- Architecture
- Quick Start
- Individual augmentation
- Full pipeline from config
- Build the paper's streaming-noise augmentation pipeline
- Process a sequence
- Reset each temporal augmentation within the pipeline to inform about the
- length of the upcoming frame sequence
- Execute the augmentation pipeline on the frame sequence
- Standard augmentations (random, per-frame)
- Supported Data Format and Conversions
- numpy uint8 (H, W, C) or (B, H, W, C) → tensor float32 (B, C, H, W)
- uint8 values are normalised to [0, 1] by dividing by 255
- tensor float32 → numpy uint8
- Standard Augmentation
- `get_image_augmentation_pipeline`
- Temporal Augmentation Classes
- Common Parameters
- Common Methods
- `TemporalAffineAugmentation`
- `TemporalColorJitterAugmentation`
- `TemporalScrubsAugmentation`
- `TemporalPixelationBlocksAugmentation`
- `TemporalFuzzinessAugmentation`
- `TemporalGhostingAugmentation`
- Magic Constants Reference

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Augmentation Examples

> Rows: Original, Standard (per-frame)

### Architecture and design: Architecture

> temporal_augmentations/ ├── __init__.py #

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Jupyter Notebook | 8,737,788 |
| Python | 51,680 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: einops, ipykernel, ipython, kornia, matplotlib, notebook, numpy, opencv-python, pytest, torch

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 0
- Forks at capture: 2
- Last updated: 2026-07-29T16:47:55Z
- Last pushed: 2026-07-29T16:47:34Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/temporal_streaming_augmentations_for_imitation_learning)
- [README](https://github.com/microsoft/temporal_streaming_augmentations_for_imitation_learning/blob/main/README.md)
- [Issues](https://github.com/microsoft/temporal_streaming_augmentations_for_imitation_learning/issues)
- [Releases](https://github.com/microsoft/temporal_streaming_augmentations_for_imitation_learning/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
