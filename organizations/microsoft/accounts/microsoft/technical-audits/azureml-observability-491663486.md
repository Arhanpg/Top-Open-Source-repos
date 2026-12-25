# microsoft/AzureML-Observability

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/AzureML-Observability
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:37:29+00:00

## Project purpose

The Azure ML Observability solution accelerator provides libraries for model monitoring and data drift analysis.

## Why this project is used

Scalable solution for ML Observability

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: azure-identity, azure-kusto-data, azure-kusto-ingest, azure-mgmt-kusto, jupyter-dash
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: aml-obs-client/obs/__init__.py, aml-obs-client/obs/drift/__init__.py, aml-obs-client/obs/drift/_version.py, aml-obs-client/obs/drift/adhoc_analysis.py

## Setup and usage

- Check out quick start notebooks: 1. Solution provisioning
- Check out quick start notebooks: This notebook will help you to understand how to provision Azure Resources
- Check out quick start notebooks: This notebook will help you to understand how to collect data. To monitor metrics, you need to import ADX dashboard template to ADX that you created from the previous notebook _1. Solution provisioning_
- Check out quick start notebooks: This notebook will help you to understand how to run data drift detection job

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/AzureML-Observability/blob/main/README.md
- README SHA: c57a468d6f478ca49a8602f9056642361b417b7e
- Manifests: aml-obs-client/setup.py, aml-obs-collector/requirements.txt, aml-obs-collector/setup.py
- Sampled source files: aml-obs-client/obs/__init__.py, aml-obs-client/obs/drift/__init__.py, aml-obs-client/obs/drift/_version.py, aml-obs-client/obs/drift/adhoc_analysis.py
- Git tree state: captured
- Evidence fingerprint: 7c78f026eaf50bb09de58da11b31450694bff8900526384bfa8584cd6233d666

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
