# Azure/airflow-provider-azure-machinelearning

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/airflow-provider-azure-machinelearning
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:29:28+00:00

## Project purpose

Airflow Provider for Azure Machine Learning

## Why this project is used

Airflow provider for Azure Machine Learning

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python, Dockerfile, Makefile, Roff
- Frameworks/libraries: Unknown / not established
- Dependency names: apache-airflow, azure-ai-ml, black, flake8, pre-commit, pytest, setuptools, twine, wheel
- Build/package tools: Docker build configuration, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: airflow_provider_azure_machinelearning/example_dags/dags_data/jobs/single-step/lightgbm/iris/src/main.py, airflow_provider_azure_machinelearning/example_dags/dags_data/jobs/single-step/lightgbm/src/main.py, airflow_provider_azure_machinelearning/example_dags/dags_data/jobs/single-step/scikit-learn/diabetes/src/main.py, airflow_provider_azure_machinelearning/example_dags/dags_data/jobs/pipeline/1g_pipeline_with_parallel_nodes/src/file_batch_inference.py

## Setup and usage

- Installation: In you Apache Airflow instance, run:
- Installation: pip install airflow-provider-azure-machinelearning
- Installation: Or, try it out by following examples in the dev folder, or Airflow's How-to-Guide to set up Airflow in Docker containers.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/airflow-provider-azure-machinelearning/blob/main/README.md
- README SHA: 437d0129e646a51f050270efcba8c83dbef39232
- Manifests: Makefile, pyproject.toml, dev/requirements.txt, dev/local/Dockerfile, dev/local/Makefile, dev/pypi/Makefile
- Sampled source files: airflow_provider_azure_machinelearning/example_dags/dags_data/jobs/single-step/lightgbm/iris/src/main.py, airflow_provider_azure_machinelearning/example_dags/dags_data/jobs/single-step/lightgbm/src/main.py, airflow_provider_azure_machinelearning/example_dags/dags_data/jobs/single-step/scikit-learn/diabetes/src/main.py, airflow_provider_azure_machinelearning/example_dags/dags_data/jobs/pipeline/1g_pipeline_with_parallel_nodes/src/file_batch_inference.py
- Git tree state: captured
- Evidence fingerprint: d8d4265a8890539500393b5c59e10844df9020d917c8c3e651feb0c9d315b062

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
