# microsoft/vattention

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/vattention](https://github.com/microsoft/vattention)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/vattention/blob/main/README.md)
- README blob SHA: bacc31fcc632b194d3889e22195f47bbee240198
- README bytes captured: 12432
- README truncated at capture limit: False
- Repository ID: 799822141
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Dynamic Memory Management for Serving LLMs without PagedAttention

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T15:35:52+00:00

### Short excerpt (up to 300 words)

> vAttention is a memory Using this repo requires Using this repo requires

### README headings

- Introduction
- Content
- Installation and Dependencies
- the libtorch version has to match with the torch version, and we have tested only v2.3.0
- build sarathi-serve
- build vattention
- Running Benchmarks
- testing the setup:
- run benchmarks for performance evaluation:
- Configuring attention backends
- Using smaller page sizes
- OpenAI Compatible API
- for example, run Yi-6B on a single GPU with fa_paged attention backend
- or, run Llama-3-8B on two GPUs with fa_vattn attention backend using 2MB pages
- Export API Key and URL
- running a static trace
- running a dynamic trace
- Using vAttention APIs for memory management in LLM serving
- Citation
- Acknowledgment

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> vAttention is a memory

### Getting started and usage: Installation and Dependencies

> Using this repo requires

### Technology and requirements: Installation and Dependencies

> Using this repo requires

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| C | 72,366,459 |
| HTML | 52,617,217 |
| C++ | 18,035,045 |
| Cuda | 10,724,534 |
| Python | 2,752,237 |
| CMake | 321,500 |
| Shell | 298,875 |
| Makefile | 117,764 |
| JavaScript | 60,940 |
| Jupyter Notebook | 60,575 |
| CSS | 31,495 |
| Linker Script | 1,216 |
| Batchfile | 765 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- nvidia-vattn-uvm-driver/Makefile (capture: captured)
- pod_attn/Makefile (capture: captured)
- pod_attn/requirements.txt (capture: captured) — dependency clues: matplotlib, ninja, numpy, packaging, seaborn, torch
- pod_attn/setup.py (capture: captured)
- sarathi-lean/Makefile (capture: captured)
- sarathi-lean/pyproject.toml (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 527
- Forks at capture: 48
- Last updated: 2026-11-30T03:00:01Z
- Last pushed: 2026-08-24T12:25:22Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/vattention)
- [README](https://github.com/microsoft/vattention/blob/main/README.md)
- [Issues](https://github.com/microsoft/vattention/issues)
- [Releases](https://github.com/microsoft/vattention/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
