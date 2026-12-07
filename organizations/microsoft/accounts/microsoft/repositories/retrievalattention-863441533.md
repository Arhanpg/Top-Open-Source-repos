# microsoft/RetrievalAttention

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/RetrievalAttention](https://github.com/microsoft/RetrievalAttention)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/RetrievalAttention/blob/main/README.md)
- README blob SHA: 26b79c992d9980debc12af648ebb48cd8d164c05
- README bytes captured: 14653
- README truncated at capture limit: False
- Repository ID: 863441533
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

[VLDB 26, NeurIPS 25] Scalable long-context LLM decoding that leverages sparsity—by treating the KV cache as a vector storage system.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T15:46:35+00:00

### Short excerpt (up to 300 words)

> conda create -n retroinfer

### README headings

- RetroInfer
- :fire: News
- :zap: Getting Started
- Environment Setup
- firstly install miniconda if you don't have it, then create a new conda environment:
- install conda packages
- install python packages
- Install Kernels
- If you want to use MInference, install the following package:
- If you want to use XAttention, install the following kernels:
- go back to root directory
- Simple Test
- API
- load tokenizer and model
- load RetroInfer config
- generate outputs
- :dart: Run Benchmark
- [RULER](https://github.com/NVIDIA/RULER)
- [LongBench](https://github.com/THUDM/LongBench)
- [Reasoning Benchmark](https://github.com/QwenLM/Qwen2.5-Math)
- :bar_chart: Reproduce Throughput Results
- Firstly, install the numactl package
- run scripts
- :clipboard: Add New Sparsity Methods
- :bulb: Reference
- Contributing
- Trademarks

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: firstly install miniconda if you don't have it, then create a new conda environment:

> conda create -n retroinfer

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,538,769 |
| Cuda | 114,163 |
| Shell | 29,771 |
| ANTLR | 16,073 |
| C++ | 4,325 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: apache-tvm-ffi, argparse, bs4, cuda-python, datasets, evaluate, fire, flashinfer-python, fuzzywuzzy, html2text, huggingface-hub, jieba, ninja, numpy, nvidia-cudnn-frontend, nvidia-cutlass-dsl, packaging, psutil, pybind11, rouge
- benchmark/reasoning/requirements.txt (capture: captured) — dependency clues: Pebble, python_dateutil, timeout-decorator, word2number
- library/retroinfer/setup.py (capture: captured)
- benchmark/reasoning/latex2sympy/requirements.txt (capture: captured) — dependency clues: antlr4-python3-runtime, mpmath, sympy
- benchmark/reasoning/latex2sympy/setup.py (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 159
- Forks at capture: 38
- Last updated: 2026-11-30T09:20:07Z
- Last pushed: 2026-12-03T06:52:52Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/RetrievalAttention)
- [README](https://github.com/microsoft/RetrievalAttention/blob/main/README.md)
- [Issues](https://github.com/microsoft/RetrievalAttention/issues)
- [Releases](https://github.com/microsoft/RetrievalAttention/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
