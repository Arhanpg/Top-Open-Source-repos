# SAP-samples/aicore-multioutput-regression-restaurant-inspections

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/aicore-multioutput-regression-restaurant-inspections
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-30T16:19:30+00:00

## Project purpose

Assessing risk or criticality often requires manual input from experts and rarely benefits from past assessments. This makes the overall process time-consuming and potentially leads to inconsistency over time. To digitize the computation of the criticality, we propose a machine learning (ML) service for criticality assessments in this mission. The assessments that are used throughout this mission are exemplary and based on restaurant inspections where a health inspector, the expert, screens a restaurant and protocols violations. In the end the inspector comes up with a suitable score for the restaurant. The provided data comes from a publicly available dataset (Restaurant Scores - LIVES Standard in San Francisco published by Public Health) which has been restructured to fit the ML approach of multi-output-regression. Since the SAP Data Attribute Recommendation service (DAR) does not supp

## Why this project is used

A machine learning service that leverages the capabilities of SAP Business Technology Platform (SAP AI Core and SAP AI Launchpad) for criticality assessments.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Flask, PyYAML, Pygments, ai-api-client-sdk, asttokens, backcall, certifi, charset-normalizer, debugpy, decorator, entrypoints, executing, gunicorn, idna, ipykernel, ipython, jedi, joblib, jupyter-client, jupyter-core, lightgbm, matplotlib-inline, nest-asyncio, packaging, pandas, parso, pexpect, pickleshare, prompt-toolkit, psutil, ptyprocess, pure-eval, pyhumps, pyparsing, python-dateutil, pyzmq, requests, scikit_learn, sentence_transformers, six, stack-data, tornado, traitlets, urllib3, wcwidth
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/serve/serve.py, src/train/train.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP-samples/aicore-multioutput-regression-restaurant-inspections/blob/main/README.md
- README SHA: c15c38e7e8be78d6d37b68d06083d4424e2bb72a
- Manifests: requirements.txt, src/serve/Dockerfile, src/serve/requirements.txt, src/train/Dockerfile, src/train/requirements.txt
- Sampled source files: src/serve/serve.py, src/train/train.py
- Git tree state: captured
- Evidence fingerprint: f1fb3be37c4d425fe8a0d855e19258bf85fed76a81bf00be2c577eb26f953e58

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
