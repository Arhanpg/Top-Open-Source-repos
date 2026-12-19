# NVIDIA/build-system-archive-import-examples

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/build-system-archive-import-examples
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T18:52:37+00:00

## Project purpose

Examples for importing precompiled binary tarball and zip archives into various CI/CD build and packaging systems

## Why this project is used

Examples for importing precompiled binary tarball and zip archives into various build and packaging systems

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, Makefile, Starlark, CMake
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: debian/meta/stubrepo-debian.sh, parse_redist.py, rpm/meta/stubrepo-rpm.sh, shell-parse.sh

## Setup and usage

- Python Usage: usage: parse_redist.py (-u URL | [-l LABEL] [-p PRODUCT] | --channel CHANNEL) [-o OUTPUT] [--list]
- Python Usage: option filters: [--component COMPONENT] ([--os OS] [--arch ARCH])
- Python Usage: option toggles: [--no-download] [--no-checksum] [--no-extract] [--no-flatten]
- Python Usage: > note: for this reference script, Python 3.8 or later is required
- BASH Usage: USAGE: ./shell-parse.sh (--url= | [--product=] [--label=]) [--input=] [--output=]
- BASH Usage: [--component=] [--os=] [--arch=] [--variant=]
- BASH Usage: [-W] [-S] [-X] [-F] [--list] [--latest] [--help]
- BASH Usage: > note: for this reference script, jq, curl, wget, etc. are required

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/build-system-archive-import-examples/blob/main/README.md
- README SHA: 854ecd66f2174eb506e7f4b185f801d82d1be6e2
- Manifests: pyproject.toml, debian/Makefile, rpm/Makefile, cmake/1_FindCUDAToolkit/CMakeLists.txt, cmake/2_ExternalProject/CMakeLists.txt
- Sampled source files: debian/meta/stubrepo-debian.sh, parse_redist.py, rpm/meta/stubrepo-rpm.sh, shell-parse.sh
- Git tree state: captured
- Evidence fingerprint: 11bd77e571bc9f608529e4c6a0c06d09ff737c192b36b283b5e0376e2ddc1a9e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
