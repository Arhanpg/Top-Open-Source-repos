# rapidsai/velox-testing

- Company: NVIDIA
- Account: rapidsai
- Repository: https://github.com/rapidsai/velox-testing
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T03:07:20+00:00

## Project purpose

This repository contains infrastructure for Velox, Presto, and Spark Gluten functional and benchmark testing. The scripts in this repository are intended to be usable by CI/CD systems, such as GitHub Actions, as well as usable for local development and testing.

## Why this project is used

This repository contains infrastructure for Velox, Presto, and Spark Gluten functional and benchmark testing. The scripts in this repository are intended to be usable by CI/CD systems, such as GitHub Actions, as well as usable for local development and testing.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell, Python, Dockerfile, Jinja
- Frameworks/libraries: Unknown / not established
- Dependency names: Jinja2, Pygments, certifi, charset-normalizer, click, duckdb, httpx, idna, iniconfig, packaging, pandas, pluggy, presto-python-client, psutil, pyarrow, pytest, requests, simple-term-menu, six, sqlglot, urllib3
- Build/package tools: Docker build configuration, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: scripts/workflow_status/lib/__init__.py, scripts/workflow_status/lib/ai.py, scripts/workflow_status/lib/config.py, scripts/workflow_status/lib/formatting.py

## Setup and usage

- sccache Usage: sccache has been integrated to significantly accelerate both Velox and Presto native builds using remote S3 caching and optional distributed compilation. On cache hits, pre-compiled object files are downloaded from S3 instead of recompiling, significantly speeding up builds across machines and repeat runs.
- sccache Usage: The fork rapidsai/sccache is integrated and configured for use with the rapidsai GitHub organization. The sccache scripts are located in scripts/sccache/ and shared by both Velox and Presto build pipelines.
- Quick Start (Pre-built JAR): Alternatively, a pre-built static JAR file for CPU can be downloaded directly. A convenience script is provided:
- Quick Start (Pre-built JAR): cd velox-testing/spark_gluten/scripts
- Quick Start (Pre-built JAR): ./download_gluten.sh # Downloads Gluten JAR to testing/spark-gluten-install/

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/rapidsai/velox-testing/blob/main/README.md
- README SHA: ba64b4ad42b04219334c8f162314eef0abad8b7c
- Manifests: pyproject.toml, .devcontainer/Dockerfile, benchmark_data_tools/requirements.txt, benchmark_reporting_tools/requirements.txt, template_rendering/requirements.txt, presto/testing/requirements.txt
- Sampled source files: scripts/workflow_status/lib/ai.py, scripts/workflow_status/lib/config.py, scripts/workflow_status/lib/formatting.py
- Git tree state: captured
- Evidence fingerprint: 2f82e2e6809a006e1bbe1d20181607c9f6b1d3786243f9f5e561b3f5696c4868

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
