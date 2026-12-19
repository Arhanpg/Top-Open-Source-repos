# amazon-science/faithful_and_efficient_api_call_generation

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/faithful_and_efficient_api_call_generation
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T23:50:21+00:00

## Project purpose

This repository contains the source code (huggingface transformers version) for the EMNLP 2024 findings paper: FANTAstic SEquences and Where to Find Them: Faithful and Efficient API Call Generation through State-tracked Constrained Decoding and Reranking

## Why this project is used

This repository contains the source code (huggingface transformers version) for the EMNLP 2024 findings paper: FANTAstic SEquences and Where to Find Them: Faithful and Efficient API Call Generation through State-tracked Constrained Decoding and Reranking

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: accelerate, bert-score, datasets, en-core-web-md, jupyter, matplotlib, nltk, numpy, pandas, scikit-learn, scipy, spacy, torch, tqdm, transformers
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/constrained_apibank.py, src/constrained_dstc8.py, src/prepare_constraints.py, src/prepare_reranker_training_data.py

## Setup and usage

- Usage: python prepare_constraints.py [-h] [--config_file CONFIG_FILE]
- Usage: [--output_dir OUTPUT_DIR] [--model MODEL]
- Usage: [--api_data API_DATA]
- Usage: python constrained_apibank.py [-h] --model_path MODEL_PATH --dataset_path
- Usage: DATASET_PATH --output_file OUTPUT_FILE
- Usage: --split_type SPLIT_TYPE
- Usage: [--gpu_device GPU_DEVICE]
- Usage: [--config_file CONFIG_FILE]

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/faithful_and_efficient_api_call_generation/blob/main/README.md
- README SHA: eb524012a87ff1696350715ea5f9e636be6033bb
- Manifests: requirements.txt
- Sampled source files: src/constrained_apibank.py, src/constrained_dstc8.py, src/prepare_constraints.py, src/prepare_reranker_training_data.py
- Git tree state: captured
- Evidence fingerprint: f309e8a0142a7981e1172f7ddb10d35a26e7a3369a0c0fefffa7253ff558a54c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
