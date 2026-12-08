# microsoft/SeerAttention

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/SeerAttention](https://github.com/microsoft/SeerAttention)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/SeerAttention/blob/main/README.md)
- README blob SHA: 472e4e4524d2696d2d3635d1fc18a311eeaaa187
- README bytes captured: 9779
- README truncated at capture limit: False
- Repository ID: 869385351
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

SeerAttention: Learning Intrinsic Sparse Attention in Your LLMs

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T05:38:58+00:00

### Short excerpt (up to 300 words)

> **Trainable Sparse Attention** - BASE_MODEL=Qwen/Qwen3-4B bash run_distillation_decode.sh

### README headings

- SeerAttention: Learning Intrinsic Sparse Attention in Your LLMs
- Key Features
- News
- Hugging Face Models
- SeerAttention-R: AttnGate for Sparse Decoding
- AttnGate for Sparse Prefill
- Quick Start
- 1. Environment
- 2. Inference with AttnGate Adapter
- SeerAttention-R: sparse decoding
- Token budget based sparsity selection. You can also use threshold method
- SeerAttention: sparse prefill
- Threshold based sparsity selection. You can also use Top-k method
- Ready to inference
- 3. Training your AttnGates
- Run the script to train SeerAttention-R Qwen3-4B decoding gate
- Replace BASE_MODEL to the pretrain model you want to train.
- Currently only support Qwen2 and Qwen3 architecture.
- You might need to change the default to chat_template to keep the tokens between <think> </think>. See `chat_template` for examples.
- Run the script to train llama-3.1-8b prefill gate
- Citation
- Contributing
- Trademarks

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Key Features

> **Trainable Sparse Attention** -

### Getting started and usage: You might need to change the default to chat_template to keep the tokens between <think> </think>. See `chat_template` for examples.

> BASE_MODEL=Qwen/Qwen3-4B bash run_distillation_decode.sh

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,115,868 |
| Cuda | 73,615 |
| Shell | 28,518 |
| C++ | 26,087 |
| TeX | 5,313 |
| Makefile | 50 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- requirements.txt (capture: captured) — dependency clues: Pebble, accelerate, antlr4-python3-runtime, datasets, deepspeed, huggingface_hub, latex2sympy2, matplotlib, numpy, protobuf, psutil, pytest, sentencepiece, sympy, tabulate, tilelang, timeout-decorator, tqdm, transformers, triton
- setup.py (capture: captured)
- eval/longbench/requirements.txt (capture: captured) — dependency clues: datasets, einops, fschat, fuzzywuzzy, jieba, pytest, python-Levenshtein, rouge, torch, tqdm, transformers
- eval/ruler/requirements.txt (capture: captured) — dependency clues: IPython, PyYAML, accelerate, bs4, datasets, editdistance, flask, flask_restful, google-generativeai, html2text, huggingface-hub, hydra-core, inflect, jiwer, lhotse, librosa, nemo_toolkit, nltk, pyannote.audio, pytorch_lightning
- eval/longbench/retrieval/requirements.txt (capture: captured) — dependency clues: beir, openai, rank_bm25

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 224
- Forks at capture: 23
- Last updated: 2026-11-01T14:41:26Z
- Last pushed: 2026-12-04T01:38:42Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/SeerAttention)
- [README](https://github.com/microsoft/SeerAttention/blob/main/README.md)
- [Issues](https://github.com/microsoft/SeerAttention/issues)
- [Releases](https://github.com/microsoft/SeerAttention/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
