# microsoft/MInference

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/MInference](https://github.com/microsoft/MInference)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/MInference/blob/main/README.md)
- README blob SHA: 701feb2ee0b8568e537c82263a78f535b441253a
- README bytes captured: 23042
- README truncated at capture limit: False
- Repository ID: 804362023
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

[NeurIPS'24 Spotlight, ICLR'25, ICML'25] To speed up Long-context LLMs' inference, approximate and dynamic sparse calculate the attention, which reduces inference latency by up to 10x for pre-filling on an A100 while maintaining accuracy.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T11:04:13+00:00

### Short excerpt (up to 300 words)

> https://github.com/microsoft/MInference/assets/30883354/52613efc-738f-4081-8367-7123c81d6b19 _Now, you can Torch FlashAttention-2 (Optional) Triton

### README headings

- 📰 News
- TL;DR
- 🎥 Overview
- 🎯 Quick Start
- Requirements
- Supported Efficient Methods
- Supported Models
- How to use MInference
- Patch MInference Module,
- If you use the local path, please use the model_name from HF when initializing MInference.
- Using sparse kv methods, e.g. snapkv, quest, retr_attn, kivi
- Patch MInference Module,
- If you use the local path, please use the model_name from HF when initializing MInference.
- Patch MInference Module,
- If you use the local path, please use the model_name from HF when initializing MInference.
- SCBench
- Load Data
- Data Format
- Experiments
- Single-GPU, in Multi-Turn Mode
- Multi-GPU, in Multi-Turn Mode
- Multi-GPU, in Multi-Request Mode
- Single-GPU, in Multi-Turn Mode, using attn_type: vllm, kv_type: dense
- Multi-GPU, in Multi-Turn Mode, using attn_type: vllm, kv_type: dense
- Multi-GPU, in Multi-Request Mode, using attn_type: vllm, kv_type: dense
- FAQ
- Citation
- Contributing
- Trademarks

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> https://github.com/microsoft/MInference/assets/30883354/52613efc-738f-4081-8367-7123c81d6b19 _Now, you can

### Technology and requirements: Requirements

> Torch FlashAttention-2 (Optional) Triton

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 2,001,109 |
| Shell | 58,854 |
| Cuda | 5,986 |
| C++ | 583 |
| Makefile | 559 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- setup.py (capture: captured)
- mtraining/requirements.txt (capture: captured) — dependency clues: datasets, mosaicml-streaming, tensorboard, transformers
- mtraining/setup.py (capture: captured)
- scbench/requirements.txt (capture: captured) — dependency clues: datasets, evaluate, jieba, nltk, rich, rouge, rouge_score, tempdir, tree_sitter, tree_sitter_languages
- experiments/infinite_bench/requirements.txt (capture: captured) — dependency clues: evaluate, jieba, nltk, rouge, rouge_score

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 1231
- Forks at capture: 86
- Last updated: 2026-11-27T17:32:39Z
- Last pushed: 2026-11-24T00:44:48Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/MInference)
- [README](https://github.com/microsoft/MInference/blob/main/README.md)
- [Issues](https://github.com/microsoft/MInference/issues)
- [Releases](https://github.com/microsoft/MInference/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
