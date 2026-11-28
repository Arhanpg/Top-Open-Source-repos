# microsoft/best-route-llm

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/best-route-llm](https://github.com/microsoft/best-route-llm)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/best-route-llm/blob/main/README.md)
- README blob SHA: acfdfadfba3c0c259d3ea6e4902c08dee2cb831b
- README bytes captured: 10531
- README truncated at capture limit: False
- Repository ID: 992295765
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Efficient LLM query routing via multi-sampling. BEST-Route selects both model and number of responses based on query difficulty, cutting costs by up to 60% with <1% performance drop. From the paper:https://arxiv.org/abs/2506.22716

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-28T17:08:31+00:00

### Short excerpt (up to 300 words)

> This repository contains the 1. Python >= 3.9.

### README headings

- Adaptive LLM Routing Strategies
- Introduction
- How to Run
- Requirements
- Dataset Mixing
- - The mixed dataset (10,000 prompts) looks like:
- Response Sampling
- - The resulting dataset (10,000 prompts with 20 responses each model) looks like:
- Oracle Reward Model Scoring
- - The resulting dataset looks like:
- Cost Modeling
- - The resulting dataset looks like:
- Train-Validation-Test Split
- Proxy Reward Model Scoring
- - The resulting dataset looks like:
- Router Training
- Citation

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> This repository contains the

### Technology and requirements: Requirements

> 1. Python >= 3.9.

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 77,228 |
| Jupyter Notebook | 63,756 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: llm-blender, py-cpuinfo, torch
- setup.py (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 71
- Forks at capture: 13
- Last updated: 2026-11-18T02:36:04Z
- Last pushed: 2026-10-19T23:18:14Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/best-route-llm)
- [README](https://github.com/microsoft/best-route-llm/blob/main/README.md)
- [Issues](https://github.com/microsoft/best-route-llm/issues)
- [Releases](https://github.com/microsoft/best-route-llm/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
