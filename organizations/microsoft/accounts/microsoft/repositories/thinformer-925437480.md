# microsoft/thinformer

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/thinformer](https://github.com/microsoft/thinformer)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/thinformer/blob/main/README.md)
- README blob SHA: 8c5dabc1de42029cc48fa8810c51063a1abba109
- README bytes captured: 4045
- README truncated at capture limit: False
- Repository ID: 925437480
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A Python package for fast, high-quality attention approximation

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:05:25+00:00

### Short excerpt (up to 300 words)

> To install the thinformer

### README headings

- Thinformer
- Getting Started
- In non-causally masked attention, we assume:
- - query has shape (B, T, H, E)
- - key has shape (B, S, H, E)
- - value has shape (B, S, H, D)
- In causally masked attention, we assume:
- - query has shape (B, T, H, E)
- - key has shape (B, T, H, E)
- - value has shape (B, T, H, D)
- Contributing
- Trademarks

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Getting Started

> To install the thinformer

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 208,080 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: torch, torchaudio, torchvision
- examples/decoding/kvpress/Makefile (capture: captured)
- examples/decoding/kvpress/pyproject.toml (capture: captured) — dependency clues: accelerate, bert-score, cachetools, datasets, einops, fire, flash-attn, fuzzywuzzy, jieba, nltk, numpy, pandas, protobuf, pylatexenc, python-slugify, requests, rouge, scipy, sentencepiece, tabulate
- examples/kvcache/kvpress/Makefile (capture: captured)
- examples/kvcache/kvpress/pyproject.toml (capture: captured) — dependency clues: accelerate, bert-score, cachetools, datasets, einops, fire, flash-attn, fuzzywuzzy, jieba, nltk, numpy, pandas, protobuf, pylatexenc, python-slugify, requests, rouge, scipy, sentencepiece, tabulate

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 11
- Forks at capture: 5
- Last updated: 2026-12-01T10:47:24Z
- Last pushed: 2026-11-13T17:02:07Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/thinformer)
- [README](https://github.com/microsoft/thinformer/blob/main/README.md)
- [Issues](https://github.com/microsoft/thinformer/issues)
- [Releases](https://github.com/microsoft/thinformer/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
