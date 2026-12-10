# NVIDIA/NeMo-speech-data-processor

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/NeMo-speech-data-processor
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-10T13:04:44+00:00

## Project purpose

The Speech Data Processor (SDP) is a toolkit designed to simplify the processing of speech datasets. It minimizes the boilerplate code required and allows for easy sharing of processing steps. SDP's philosophy is to represent processing operations as 'processor' classes, which take in a path to a NeMo-style data manifest as input (or a path to the raw data directory if you do not have a NeMo-style manifest to start with), apply some processing to it, and then save the output manifest file.

## Why this project is used

A toolkit for processing speech data and creating speech datasets

## Core features

- **Creating Manifests:** Generate manifests for your datasets.: **Creating Manifests:** Generate manifests for your datasets.
  - Evidence: README.md#Features
- **Running ASR Inference:** Automatically run ASR inference to remove utterances where the reference text differs greatly from ASR predictions.: **Running ASR Inference:** Automatically run ASR inference to remove utterances where the reference text differs greatly from ASR predictions.
  - Evidence: README.md#Features
- **Text Transformations:** Apply text-based transformations to lines in the manifest.: **Text Transformations:** Apply text-based transformations to lines in the manifest.
  - Evidence: README.md#Features
- **Removing Inaccurate Transcripts:** Remove lines from the manifest which may contain inaccurate transcripts.: **Removing Inaccurate Transcripts:** Remove lines from the manifest which may contain inaccurate transcripts.
  - Evidence: README.md#Features
- **Custom Processors:** Write your own processor classes if the provided ones do not meet your needs.: **Custom Processors:** Write your own processor classes if the provided ones do not meet your needs.
  - Evidence: README.md#Features

## Technology stack

- Languages: Python, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.py, __init__.py, dataset_configs/spanish/mls/unique_processors/clean_roman_numerals.py, dataset_configs/spanish_pc/fisher/unique_processors/create_initial_manifest_fisher_spanish.py

## Setup and usage

- Installation: SDP is officially supported for Python 3.10, but might work for other versions.
- Installation: 1. Clone the repository:
- Installation: git clone https://github.com/NVIDIA/NeMo-speech-data-processor.git
- Installation: cd NeMo-speech-data-processor
- Installation: 2. Install dependencies:
- Installation: pip install -r requirements/main.txt
- Installation: 3. Optional: If you need to use ASR, NLP parts, or NeMo Text Processing, follow the NeMo installation instructions:
- Usage: 1. Create a Configuration YAML File:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/NeMo-speech-data-processor/blob/main/README.md
- README SHA: 7e77846a91a172f9018f337271005164021b25dc
- Manifests: setup.py, docker/Dockerfile, docs/Makefile
- Sampled source files: main.py, __init__.py, dataset_configs/spanish/mls/unique_processors/clean_roman_numerals.py, dataset_configs/spanish_pc/fisher/unique_processors/create_initial_manifest_fisher_spanish.py
- Git tree state: captured
- Evidence fingerprint: 41956cc9d8bd9f7bdb056a3364e2c6175a7fdf4e0dcd4fe784a41d2eb96a4f5b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
