# NVIDIA/NeMo-Framework-Launcher

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/NeMo-Framework-Launcher
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T19:22:12+00:00

## Project purpose

> [!IMPORTANT] > NeMo Framework Launcher is compatible with NeMo version 1.0 only.

## Why this project is used

Provides end-to-end model development pipelines for LLMs and Multimodal models that can be launched on-prem or cloud-native.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: best_download, dask, hera, huggingface_hub, hydra-core, img2dataset, kubeflow-training, kubernetes, omegaconf, pydantic, pynvml, pytablewriter, requests, tqdm, zstandard
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: auto_configurator/main.py, auto_configurator/tuning/main.py, launcher_scripts/main.py, auto_configurator/tuning/src/result_analysis.py

## Setup and usage

- Installation: The NeMo Framework Launcher should be installed on a head node or a local machine in a virtual python environment.
- Installation: git clone https://github.com/NVIDIA/NeMo-Framework-Launcher.git
- Installation: cd NeMo-Framework-Launcher
- Installation: pip install -r requirements.txt
- Usage: The best way to get started with the NeMo Framework Launcher is go through
- Usage: the NeMo Framework Playbooks
- Usage: After everything is configured in the .yaml files, the Launcher can be run with:
- Usage: Since the Launcher uses Hydra,

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/NeMo-Framework-Launcher/blob/main/README.md
- README SHA: 6bffce1b9be4f00dc618b979e32c53100c739112
- Manifests: Dockerfile, requirements.txt, csp_tools/aws/Dockerfile
- Sampled source files: auto_configurator/main.py, auto_configurator/tuning/main.py, launcher_scripts/main.py, auto_configurator/tuning/src/result_analysis.py
- Git tree state: captured
- Evidence fingerprint: 0e29dd697b22ef25ef18661771d6a8a140fb14aa3d6a2fdc7f6186e0c74d94ff

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
