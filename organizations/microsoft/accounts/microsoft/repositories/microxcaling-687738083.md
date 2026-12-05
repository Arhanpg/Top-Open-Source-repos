# microsoft/microxcaling

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/microxcaling](https://github.com/microsoft/microxcaling)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/microxcaling/blob/main/README.md)
- README blob SHA: a6d8b726e8f869daf46b3eaf056e4aa38abeffb2
- README bytes captured: 15844
- README truncated at capture limit: False
- Repository ID: 687738083
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

PyTorch emulation library for Microscaling (MX)-compatible data formats

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T01:58:52+00:00

### Short excerpt (up to 300 words)

> We recommend using Nvidia-PyTorch

### README headings

- MX Pytorch Emulation Library #
- Requirements ##
- Trademark Notice ##
- Integration Guide ##
- Files ##
- Configuration ####
- Basic Operators ####
- Linear Functions and Layers ####
- Elementwise Functions and Layers ####
- Custom CUDA Extension ####
- Spec Configuration ##
- MX Options ###
- Spec Concrete MX-Compatible Formats ###
- MXFP8_e5m2 matmuls with bfloat16 vector ops, forward pass only
- MXFP4_e2m1 matmuls with bfloat16 vector ops, forward pass only
- MXINT8 matmuls with bfloat16 vector ops, forward pass only
- Backward Pass Quantization ###
- W and A ###
- MX Option Parsing ###
- Example on how to setup and parse MX config flags
- Testing ##
- Numerics ##
- Pytorch CUDA Inaccuracies ###
- NaNs/Infs ###
- Denorms ###
- Rounding ###
- MXINT 2's Complement ###
- CUDA Extensions ##
- Contributing
- Trademarks

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Requirements

> We recommend using Nvidia-PyTorch

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 296,817 |
| Cuda | 44,052 |
| C++ | 11,333 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: torch, torchaudio, torchvision
- requirements.txt (capture: captured) — dependency clues: ninja, packaging, pytest, torch, torchaudio, torchvision

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 364
- Forks at capture: 56
- Last updated: 2026-11-29T07:41:06Z
- Last pushed: 2026-07-17T20:22:49Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/microxcaling)
- [README](https://github.com/microsoft/microxcaling/blob/main/README.md)
- [Issues](https://github.com/microsoft/microxcaling/issues)
- [Releases](https://github.com/microsoft/microxcaling/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
