# google/break-a-scene

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/break-a-scene
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T20:12:51+00:00

## Project purpose

> **Break-A-Scene: Extracting Multiple Concepts from a Single Image** > > Omri Avrahami , > > Given a single image with multiple concepts, annotated by loose segmentation masks, our method can learn a distinct token for each concept, and use natural language guidance to re-synthesize the individual concepts or combinations of them in various contexts.

## Why this project is used

Official implementation for "Break-A-Scene: Extracting Multiple Concepts from a Single Image" [SIGGRAPH Asia 2023]

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: inference.py, ptp_utils.py, train.py

## Setup and usage

- Installation: Install the conda virtual environment:
- Installation: conda env create -f environment.yml
- Installation: conda activate break-a-scene
- Installation: conda install pytorch==1.13.1 torchvision==0.14.1 torchaudio==0.13.1 pytorch-cuda=11.7 -c pytorch -c nvidia

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/break-a-scene/blob/main/README.md
- README SHA: 4f146850aa53d31815f04e75cd51848117c770cf
- Manifests: none
- Sampled source files: inference.py, ptp_utils.py, train.py
- Git tree state: captured
- Evidence fingerprint: 7f7406dcf8921421e3e198562e4defb9eb29a9e0dadb93a3261bb87cb3272537

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
