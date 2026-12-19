# Azure/BatchAIAnomalyDetection

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/BatchAIAnomalyDetection
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T14:48:43+00:00

## Project purpose

> This architecture uses Batch AI. The Azure Batch AI service is retiring March 2019, and its at-scale training and scoring capabilities are now available in Azure Machine Learning Service. The reference architecture will be updated soon to use Machine Learning, which offers a managed compute target called Azure Machine Learning Compute for training, deploying, and scoring machine learning models. The repo for the version using Azure Machine Learning can be accessed here.

## Why this project is used

Batch AI for anomaly detection

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: azure, numpy, pandas, scikit-learn, scipy
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: batchai/predict.py, sched/submit_jobs.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/BatchAIAnomalyDetection/blob/master/README.md
- README SHA: 3ccc9030e11be0318221bcf18859c7ca07263d36
- Manifests: batchai/Dockerfile, batchai/requirements.txt, sched/Dockerfile, sched/requirements.txt
- Sampled source files: batchai/predict.py, sched/submit_jobs.py
- Git tree state: captured
- Evidence fingerprint: 39c5fc7016c1c8719bd6f95f2e55f9e3a9ca893322f3a7db3b4710a9f0fda278

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
