# microsoft/SPARROW-Engine

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/SPARROW-Engine](https://github.com/microsoft/SPARROW-Engine)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/SPARROW-Engine/blob/main/README.md)
- README blob SHA: 4cc17025d4ea786656ba4f23142e8095d55e0ca9
- README bytes captured: 30973
- README truncated at capture limit: False
- Repository ID: 1285631598
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-14T06:42:04+00:00

### Short excerpt (up to 300 words)

> cross build -p sparrow-engine-mobile If brew isn't right Sparrow Engine is engine-only: The sparrow-engine-gpu formula ships

### README headings

- Sparrow Engine
- Quickstart
- Easiest: Homebrew (macOS arm64 / brew-Linux x86_64)
- One-time: download a model from the Zenodo bundle (brew doesn't ship models)
- GPU host prerequisites
- Alternative install paths
- Linux / macOS — clone the repo and run from its root
- Windows PowerShell — clone the repo and run from its root
- Python package only (PyPI)
- CPU
- GPU (Linux x86_64 only; requires CUDA 12.6 runtime on the host)
- CPU
- GPU (Linux x86_64 only; requires CUDA 12.6 runtime on the host)
- Docker image (server deployments)
- CPU image (~61 MB compressed, ~170 MB extracted)
- GPU image (~2.2 GB compressed, ~3.7 GB extracted)
- CPU (Option A pull)
- GPU (requires NVIDIA Container Toolkit on the host)
- Verify
- Edge / ARM — the mobile flavor (`spe-mobile`)
- cross-build the CLI (use --features ffi for the cdylib instead)
- run a config-described cascade over WAVs
- (model catalog = {model_dir}/{id}/manifest.toml + {pipeline}/pipeline.toml)
- Model zoo
- Default path (auto-detected — env var only needed if you want to be explicit):
- Custom path (required if you used `--dest /opt/sparrow-models`):
- Published 92-entry model-zoo catalogue
- Camera Trap — Detectors (21)
- Camera Trap — Classifiers (37)
- Acoustics — Detectors (5)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: cross-build the CLI (use --features ffi for the cdylib instead)

> cross build -p sparrow-engine-mobile

### Getting started and usage: Alternative install paths

> If brew isn't right

### Architecture and design: Architecture

> Sparrow Engine is engine-only:

### Technology and requirements: GPU host prerequisites

> The sparrow-engine-gpu formula ships

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Rust | 3,708,286 |
| Python | 423,067 |
| Shell | 382,972 |
| C | 100,489 |
| Cuda | 53,455 |
| PowerShell | 48,803 |
| C# | 46,806 |
| Ruby | 11,954 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- sparrow-engine/Cargo.toml (capture: captured)
- sparrow-engine/sparrow-engine-cli/Cargo.toml (capture: captured) — dependency clues: clap, glob, image, indicatif, serde, serde_json, sparrow-engine-cpu, sparrow-engine-gpu, tempfile, tracing-subscriber
- sparrow-engine/sparrow-engine-client/pyproject.toml (capture: captured) — dependency clues: httpx, pytest, pytest-httpserver
- sparrow-engine/sparrow-engine-core/Cargo.toml (capture: captured) — dependency clues: ab_glyph, hound, image, ndarray, realfft, rubato, serde, serde_json, sha2, sparrow-engine-types, tempfile, toml, tracing
- sparrow-engine/sparrow-engine-cpu/Cargo.toml (capture: captured) — dependency clues: cbindgen, csbindgen, half, image, log, ndarray, ort, serde, serde_json, serial_test, sparrow-engine-core, sparrow-engine-types, tempfile, tracing
- sparrow-engine/sparrow-engine-gpu/Cargo.toml (capture: captured) — dependency clues: cbindgen, csbindgen, cudarc, fast_image_resize, half, image, ndarray, nvjpeg-sys, ort, realfft, serde, serde_json, serial_test, sha2, sparrow-engine-core, sparrow-engine-types, sparrow_engine_cpu, tempfile, tracing, tracing-subscriber

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 18
- Forks at capture: 4
- Last updated: 2026-12-07T10:47:33Z
- Last pushed: 2026-12-10T19:42:46Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/SPARROW-Engine)
- [README](https://github.com/microsoft/SPARROW-Engine/blob/main/README.md)
- [Issues](https://github.com/microsoft/SPARROW-Engine/issues)
- [Releases](https://github.com/microsoft/SPARROW-Engine/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
