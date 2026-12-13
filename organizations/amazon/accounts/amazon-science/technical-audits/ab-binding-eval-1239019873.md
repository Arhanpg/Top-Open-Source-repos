# amazon-science/ab-binding-eval

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/ab-binding-eval
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-13T15:16:19+00:00

## Project purpose

This repository contains the training code for **MochiBind** and the evaluation framework used to benchmark baseline models for **antigen–antibody binding affinity prediction**, including **Graphinity**, **GeoDock**, and **Boltz2**. For details, refer to publication: A Systematic Evaluation Framework for Universal Antibody–Antigen Binding Affinity Prediction and Candidate Recommendation.

## Why this project is used

Code to support "A Systematic Evaluation Framework for Universal Antibody–Antigen Binding Affinity Prediction and Candidate Recommendation"

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: PyYAML, biopython, boto3, ipykernel, joblib, jupyter, matplotlib, numpy, pandas, pytorch-lightning, scipy, statsmodels, torch, tqdm, transformers, trueskill
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: data/sample_alphabind_pairs.py, evaluation_src/graphinity_ft/dataset_alphabind_sample.py, evaluation_src/graphinity_ft/egnn.py, evaluation_src/graphinity_ft/egnn_model_alphabind.py

## Setup and usage

- Installation and First Run: Create a clean Python environment, then install the core MochiBind requirements:
- Installation and First Run: conda create -n mochibind python=3.10
- Installation and First Run: conda activate mochibind

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-science/ab-binding-eval/blob/main/README.md
- README SHA: 002f583e6b379a59135dff3a62332e64c3717aa4
- Manifests: requirements.txt
- Sampled source files: data/sample_alphabind_pairs.py, evaluation_src/graphinity_ft/dataset_alphabind_sample.py, evaluation_src/graphinity_ft/egnn.py, evaluation_src/graphinity_ft/egnn_model_alphabind.py
- Git tree state: captured
- Evidence fingerprint: 5f7503d217e1b32f7491f24db06d5c11bb429d5b36ba44053a0f3177437e5bc8

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
