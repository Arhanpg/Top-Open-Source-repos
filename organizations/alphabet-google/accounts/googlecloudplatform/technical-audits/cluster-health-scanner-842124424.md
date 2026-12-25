# GoogleCloudPlatform/cluster-health-scanner

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cluster-health-scanner
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:46:58+00:00

## Project purpose

Cluster Health Scanner (CHS) is an end-to-end diagnostic tool for evaluating the health, performance, and reliability of TPU and GPU hardware. It abstracts away the underlying infrastructure so that the same tool runs natively on Kubernetes (including Google Kubernetes Engine (GKE)), Slurm, and standalone TPU and GPU VMs, with a unified, deterministic approach to hardware validation.

## Why this project is used

Cluster Health Scanner is an open-source E2E diagnostic tool offered by Google Cloud for evaluating the health, performance, and reliability of TPU and GPU

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, HTML, Smarty, Dockerfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: absl-py, accelerator_microbenchmarks, aiohappyeyeballs, aiohttp, aiosignal, archspec, attrs, certifi, cffi, charset-normalizer, click, colorama, contourpy, cryptography, google-cloud-compute, google-cloud-storage, kubernetes, platformdirs, protobuf, pyyaml, questionary, ramble, rich
- Build/package tools: Docker build configuration, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/chs/main.py, src/chs/__init__.py, src/chs/boh_generator.py, src/chs/cli/__init__.py

## Setup and usage

- Installation: Install CHS using either the Python package or the container image on the machine that runs the tests — **any machine with a kubeconfig** for Kubernetes, the **controller or login node** for Slurm, or **the TPU or GPU VM itself** for standalone mode (see Where to run for environment setup).
- Quickstart: > **Tip:** Append --help to any command for detailed usage, or see the CLI reference for all commands and options.

## Limitations and caveats

- Limitations: - Multiple TPU slices can be tested in parallel in a single run, with a **max** topology per slice of 4x4x4 on TPU7x and 16x16 on TPU v6e.
- Limitations: - **Cross-slice testing** is not supported; each TPU slice is tested independently.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cluster-health-scanner/blob/main/README.md
- README SHA: 4f055741f30aa281c7579616b39d997abe181a24
- Manifests: Dockerfile, pyproject.toml, requirements.txt, setup.py
- Sampled source files: src/chs/main.py, src/chs/__init__.py, src/chs/boh_generator.py, src/chs/cli/__init__.py
- Git tree state: captured
- Evidence fingerprint: 1ae0ff5ab67eef8d63b279911c79c91db099ba29f3dbcca2696ccbf0625ce5a2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
