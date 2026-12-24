# google/binja-hexagon

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/binja-hexagon
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:39:00+00:00

## Project purpose

This is a new architecture plugin for Binary Ninja reverse engineering platform. It adds support for Qualcomm's Hexagon CPUs.

## Why this project is used

This is a new architecture plugin for Binary Ninja reverse engineering platform. It adds support for Qualcomm's Hexagon CPUs.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, C++, C, CMake, Assembly, Dockerfile, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: lark-parser, pcpp
- Build/package tools: CMake configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: plugin/arch_hexagon.cc, plugin/decoder.cc, plugin/decoder.h, plugin/decoder_test.cc

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/binja-hexagon/blob/main/README.md
- README SHA: 463274875555c89622f910cb22e8660302eebf2f
- Manifests: CMakeLists.txt, requirements.txt, plugin/CMakeLists.txt, scripts/CMakeLists.txt, test_binaries/CMakeLists.txt, third_party/chromium/CMakeLists.txt
- Sampled source files: plugin/arch_hexagon.cc, plugin/decoder.cc, plugin/decoder.h, plugin/decoder_test.cc
- Git tree state: captured
- Evidence fingerprint: a8255c0c64ded3cd33d2cda465154dbe1c49fb1075b528552084ee1a249906ea

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
