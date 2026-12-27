# NVIDIA/libdeflate

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/libdeflate
- Default branch: gdeflate
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T00:12:28+00:00

## Project purpose

libdeflate is a library for fast, whole-buffer DEFLATE-based compression and decompression.

## Why this project is used

Heavily optimized library for DEFLATE/zlib/gzip and NVIDIA GDEFLATE compression and decompression

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C, Shell, Makefile, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/adler32.c, lib/adler32_vec_template.h, lib/arm/adler32_impl.h, lib/arm/cpu_features.c

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/libdeflate/blob/gdeflate/README.md
- README SHA: 41f2f803c76eabd3f6a9030f710536d67b0112b6
- Manifests: Makefile, scripts/afl-fuzz/Makefile
- Sampled source files: lib/adler32.c, lib/adler32_vec_template.h, lib/arm/adler32_impl.h, lib/arm/cpu_features.c
- Git tree state: captured
- Evidence fingerprint: c2a1d26a54e47e514c65eed71d22e1d16dfbd9a51c1ecae1cdbc82d558c82157

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
