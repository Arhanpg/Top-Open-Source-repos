# amazon-science/fraud-dataset-benchmark

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/fraud-dataset-benchmark
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T00:14:21+00:00

## Project purpose

*By Prince Grover, Zheng Li, Julia Xu, Justin Tittelfitz, Anqi Cheng, Jakub Zablocki, Jianbo Liu, and Hao Zhou*

## Why this project is used

Repository for Fraud Dataset Benchmark

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/__init__.py, src/fdb/__init__.py, src/fdb/datasets.py, src/fdb/kaggle_configs.py

## Setup and usage

- FraudDatasetBenchmark Usage: The usage is straightforward, where you create a dataset object of FraudDatasetBenchmark class, and extract useful goodies like train/test splits and eval_metrics.
- FraudDatasetBenchmark Usage: **Important note**: If you are running multiple experiments that require re-loading dataframes multiple times, default setting of downloading from Kaggle before loading into dataframe exceed the account level API limits. So, use the setting to persist the downloaded dataset and then load from the persisted data. During the first call of FraudDatase
- FraudDatasetBenchmark Usage: load_pre_downloaded=False, delete_downloaded=True
- FraudDatasetBenchmark Usage: from fdb.datasets import FraudDatasetBenchmark

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-science/fraud-dataset-benchmark/blob/main/README.md
- README SHA: afbf98081b5e3c33c96f50710c23c96818b7f4e2
- Manifests: setup.py
- Sampled source files: src/fdb/datasets.py, src/fdb/kaggle_configs.py
- Git tree state: captured
- Evidence fingerprint: 37771ed2fb101523689d944c781b385add1d45a9e85ad38e940093b68b38fed7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
