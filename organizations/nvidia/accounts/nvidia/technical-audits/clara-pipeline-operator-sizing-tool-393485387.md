# NVIDIA/clara-pipeline-operator-sizing-tool

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/clara-pipeline-operator-sizing-tool
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:38:09+00:00

## Project purpose

Cpost is a tool that will help you run your pipeline locally and provides you with the CPU and memory usage of each operators ran for the given input payload. Opeartors are ran one at a time and CPU and memory usage are sampled. The CPU and memory usage metrics are provided in a .csv format which allows further data analytics as needed.

## Why this project is used

CPOST is a CLI tool to assist with the proper sizing of Clara Deploy pipelines

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: PyYAML, psutil, pytest, requests, tabulate
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/cli.py, src/main.py, src/__init__.py, src/clarac_utils.py

## Setup and usage

- Tool to measure resource usage of Clara Platform pipeline operators: Cpost is a tool that will help you run your pipeline locally and provides you with the CPU and memory usage of each operators ran for the given input payload. Opeartors are ran one at a time and CPU and memory usage are sampled. The CPU and memory usage metrics are provided in a .csv format which allows further data analytics as needed.
- Usage: The following is the help message of cpost:
- Usage: usage: cpost [-h] [--metrics_dir METRICS_DIR] [--models_dir MODELS_DIR] [-v] [--force [{none,cont,stop}]]
- Usage: Clara Pipeline Sizing Tool CLI
- Usage: positional arguments:
- Usage: pipeline definition file path
- Usage: input payload directory
- Usage: -h, --help show this help message and exit

## Limitations and caveats

- Tool to measure resource usage of Clara Platform pipeline operators: Cpost is a tool that will help you run your pipeline locally and provides you with the CPU and memory usage of each operators ran for the given input payload. Opeartors are ran one at a time and CPU and memory usage are sampled. The CPU and memory usage metrics are provided in a .csv format which allows further data analytics as needed.

## Evidence and provenance

- README: https://github.com/NVIDIA/clara-pipeline-operator-sizing-tool/blob/main/README.md
- README SHA: 91bd4ad67f35b825d012791d42dde9e19afa5b94
- Manifests: requirements.txt, setup.py
- Sampled source files: src/cli.py, src/main.py, src/__init__.py, src/clarac_utils.py
- Git tree state: captured
- Evidence fingerprint: 3b5145f7b6a91dbc3fb9be65b7de93e1aac649f9cc3617bd4b5fe4f713b7d228

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
