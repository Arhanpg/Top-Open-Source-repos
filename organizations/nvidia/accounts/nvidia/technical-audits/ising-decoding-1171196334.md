# NVIDIA/Ising-Decoding

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/Ising-Decoding
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-07T16:07:48+00:00

## Project purpose

This repo offers AI training recipes to build, customize and deploy scalable quantum error correction **decoders**:

## Why this project is used

A set of training recipes for AI Quantum Error Correction Decoders

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Jupyter Notebook, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: code/benchmarks/bench_color_baseline.py, code/benchmarks/bench_color_datapipe_throughput.py, code/benchmarks/bench_color_inference_postproc.py, code/benchmarks/bench_color_memory_circuit_construction.py

## Setup and usage

- Quick start (train + inference): - code/scripts/local_run.sh
- Quick start (train + inference): This script runs the Hydra workflow locally (no SLURM required) and reads **one** user-facing config file:
- Quick start (train + inference): - conf/config_public.yaml

## Limitations and caveats

- Color-code limitations in this release: - The narrow conf/config_public.yaml covers single-point color
- Color-code limitations in this release: train/inference (code: color); threshold/SDR/timing sweeps and explicit
- Color-code limitations in this release: test/train/val overrides still require the standalone configs above.
- Color-code limitations in this release: - The augmented DEM precompute path covers X and Z bases. Y decomposition is not yet implemented for color codes.
- Color-code limitations in this release: - Color-code training data is generated at a fixed physical error rate p (the augmented DEM bundle is fixed-p); the surface-code path's [p_min, p_max] linspace sweep is not yet available for color.
- Color-code limitations in this release: - **Offline decoding from .dets files** (above) is not yet wired for color codes. The sample I/O layer is code-agnostic, but the color inference path only generates syndromes in-memory and decodes with Chromobius. Making it consume .dets files needs: a QCDataPipePreDecoder_ColorCode_from_stim_file datapipe, PREDECODER_STIM_SAMPLES_DIR dispatch in c

## Evidence and provenance

- README: https://github.com/NVIDIA/Ising-Decoding/blob/main/README.md
- README SHA: 88ec9aaf2ca79109b1202a2debea917eb066d684
- Manifests: Dockerfile
- Sampled source files: code/benchmarks/bench_color_baseline.py, code/benchmarks/bench_color_datapipe_throughput.py, code/benchmarks/bench_color_inference_postproc.py, code/benchmarks/bench_color_memory_circuit_construction.py
- Git tree state: captured
- Evidence fingerprint: 0995b6a6a5fbbed45dee8a26e62fc6b4a35dec70c06920c18f3d91cfba4afdb2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
