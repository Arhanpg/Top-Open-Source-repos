# GoogleCloudPlatform/fraudfinder

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/fraudfinder
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:44:56+00:00

## Project purpose

Fraudfinder FraudFinder is a golden Data to AI workshop to show an end-to-end architecture from raw data to MLOps, through the use case of real-time fraud detection. Fraudfinder is a series of labs to showcase the comprehensive Data to AI journey on Google Cloud, through the use case of real-time fraud detection. Throughout the Fraudfinder labs, you will learn how to read historical payment transactions data stored in a data warehouse, read from a live stream of new transactions, perform exploratory data analysis (EDA), do feature engineering, ingest features into a feature store, train a model using feature store, register your model in a model registry, evaluate your model, deploy your model to an endpoint, do real-time inference on your model with feature store, and monitor your model. Below you will find an image of the overall architecture:

## Why this project is used

Fraudfinder: A comprehensive lab series on how to build a real-time fraud detection system on Google Cloud

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Flask, apache_beam, google-api-python-client, google-cloud-aiplatform, google-cloud-bigquery, google-cloud-bigquery-storage, google-cloud-pipeline-components, google-cloud-pubsub, gunicorn, kfp, pandas, plotly, xgboost
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: scripts/cloud_run_model_inference/main.py, scripts/copy_bigquery_data.py, vertex_ai/deploy_model/deploy_model.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/fraudfinder/blob/main/README.md
- README SHA: 8f2bc3848bebd69b3da721642ee8ee5932c9da05
- Manifests: requirements.txt, scripts/cloud_run_model_inference/Dockerfile, scripts/cloud_run_model_inference/requirements.txt
- Sampled source files: scripts/cloud_run_model_inference/main.py, scripts/copy_bigquery_data.py, vertex_ai/deploy_model/deploy_model.py
- Git tree state: captured
- Evidence fingerprint: 52be9cef1d450c4ffc75585a44fa93be7b346039666c08c4c5760f62ba5093e7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
