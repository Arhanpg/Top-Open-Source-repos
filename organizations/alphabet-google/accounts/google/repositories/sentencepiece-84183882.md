# google/sentencepiece

- Company: Alphabet (Google)
- GitHub account: [https://github.com/google](https://github.com/google)
- Mapping status: verified
- Repository: [google/sentencepiece](https://github.com/google/sentencepiece)
- Default branch: master
- README: [Open upstream README](https://github.com/google/sentencepiece/blob/master/README.md)
- README blob SHA: 83b29e7ed3a3aac50e7dc9c0ae4fac44d3f5b715
- README bytes captured: 9886
- README truncated at capture limit: False
- Repository ID: 84183882
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Unsupervised text tokenizer for Neural Network-based text generation.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-15T07:34:48+00:00

### Short excerpt (up to 300 words)

> SentencePiece provides an easy-to-use

### README headings

- SentencePiece
- Quick Start (Python)
- Basic Example
- 1. Train a model directly from a raw text file.
- (No pre-tokenization or language-specific preprocessing required!)
- 2. Load the trained model.
- 3. Encode raw text into subword pieces (strings) or vocabulary IDs (integers).
- Output: ['▁I', '▁saw', '▁a', '▁girl', '▁with', '▁a', '▁', 'te', 'le', 's', 'c', 'o', 'pe', '.']
- Output: [9, 459, 11, 939, 44, 11, 4, 142, 82, 8, 28, 21, 132, 6]
- 4. Decode IDs or pieces back into the original text.
- The reconstruction is completely lossless and reversible!
- Output: "I saw a girl with a telescope."
- Output: "I saw a girl with a telescope."
- Why SentencePiece?
- 1. Reversible & Lossless Tokenization (Whitespace as a Basic Symbol)
- Lossless detokenization
- 2. Purely Data-Driven & Language-Independent
- 3. Subword Regularization & BPE-Dropout
- Sample different segmentations on-the-fly
- May output:
- ['▁', 'N', 'e', 'w', '▁York']
- ['▁New', '▁York']
- ['▁New', '▁Y', 'o', 'r', 'k']
- 4. Fast, Lightweight, and Self-Contained
- Performance Benchmark (SentencePiece vs. Hugging Face Fast)
- Benchmark Setup
- 1. Unigram Model: T5-base (32k vocab)
- 2. BPE Model: Gemma 3 (256k vocab)
- Why performance does not scale linearly:
- SentencePiece Lite (Zero-Dependency C++20 Runtime)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick Start (Python)

> SentencePiece provides an easy-to-use

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| C++ | 8,515,156 |
| Python | 207,911 |
| CMake | 111,223 |
| Starlark | 20,222 |
| C | 2,301 |
| Shell | 1,977 |
| Perl | 1,511 |
| Dockerfile | 689 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- CMakeLists.txt (capture: captured)
- lite/CMakeLists.txt (capture: captured)
- python/pyproject.toml (capture: captured) — dependency clues: numpy, protobuf, pytest
- python/setup.py (capture: captured)
- src/CMakeLists.txt (capture: captured)
- contrib/docker/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 12212
- Forks at capture: 1408
- Last updated: 2026-12-13T12:48:31Z
- Last pushed: 2026-12-13T12:55:37Z
- Topics: natural-language-processing, neural-machine-translation, word-segmentation

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/google/sentencepiece)
- [README](https://github.com/google/sentencepiece/blob/master/README.md)
- [Issues](https://github.com/google/sentencepiece/issues)
- [Releases](https://github.com/google/sentencepiece/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
