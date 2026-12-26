# google/ceviche-challenges

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/ceviche-challenges
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T08:52:19+00:00

## Project purpose

The ceviche_challenges module contains a suite of photonic inverse design challenge problems, backed by the open source ceviche finite difference frequency domain (FDFD) simulator, and packaged into a standard API for calculating scattering parameters and fields. Gradients and automatic differentiation capabilities are provided by HIPS autograd.

## Why this project is used

A suite of photonic inverse design challenge problems for topology optimization benchmarking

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

Architecture is not interpreted in evidence-only mode. Sampled source files: ceviche_challenges/__init__.py, ceviche_challenges/beam_splitter/__init__.py, ceviche_challenges/beam_splitter/model.py, ceviche_challenges/beam_splitter/model_test.py

## Setup and usage

- Installation: ceviche_challenges can be installed via pip:
- Installation: pip install ceviche_challenges
- Usage: ceviche_challenges provides several "prefab" component configurations, which
- Usage: live in the following submodules:
- Usage: * ceviche_challenges.beam_splitter.prefabs
- Usage: * ceviche_challenges.mode_converter.prefabs
- Usage: * ceviche_challenges.waveguide_bend.prefabs
- Usage: * ceviche_challenges.wdm.prefabs

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/ceviche-challenges/blob/main/README.md
- README SHA: f70431c56ffd1ca86a237a3ebdd1b0aa85579d90
- Manifests: setup.py
- Sampled source files: ceviche_challenges/__init__.py, ceviche_challenges/beam_splitter/__init__.py, ceviche_challenges/beam_splitter/model.py, ceviche_challenges/beam_splitter/model_test.py
- Git tree state: captured
- Evidence fingerprint: 224a5426aa6092ea21bf1fdf776299aa0345a97e1e4d30708241f2c94b67dce4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
