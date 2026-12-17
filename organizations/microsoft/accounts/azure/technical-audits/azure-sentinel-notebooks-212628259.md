# Azure/Azure-Sentinel-Notebooks

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/Azure-Sentinel-Notebooks
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T19:15:10+00:00

## Project purpose

Jupyter notebooks are an interactive development and data analysis environment hosted in a browser. The open API supported by Microsoft Sentinel allows you to use Jupyter notebooks to query, transform, analyze and visualize Microsoft Sentinel data. This makes notebooks a powerful addition to Microsoft Sentinel and is especially well-suited to ad-hoc investigations, hunting or customized workflows.

## Why this project is used

Interactive Azure Sentinel Notebooks provides security insights and actions to investigate anomalies and hunt for malicious behaviors.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python, Shell, PowerShell
- Frameworks/libraries: Unknown / not established
- Dependency names: azure.mgmt.loganalytics, azure.monitor.ingestion, azure.monitor.query, iocextract, ipywidgets, msticpy, nbformat, nltk, shap, torch, transformers
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/SentinelUtilities/__init__.py, src/SentinelUtilities/SentinelAnomalyLookup/__init__.py, src/SentinelUtilities/SentinelAnomalyLookup/anomaly_finder.py, src/SentinelUtilities/SentinelAnomalyLookup/anomaly_lookup_view_helper.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/Azure-Sentinel-Notebooks/blob/master/README.md
- README SHA: e33fbeb031a856cf2e17ce8d2b23acb23faa7855
- Manifests: requirements.txt, mitremap-notebook/requirements.txt, scenario-notebooks/Hunting-Notebooks/requirements.txt, src/SentinelUtilities/setup.py
- Sampled source files: src/SentinelUtilities/SentinelAnomalyLookup/__init__.py, src/SentinelUtilities/SentinelAnomalyLookup/anomaly_finder.py, src/SentinelUtilities/SentinelAnomalyLookup/anomaly_lookup_view_helper.py
- Git tree state: captured
- Evidence fingerprint: 3177b965bb1f4eb304e78ab16fc961faa153ff2e4a56f4ccf262776a742ab912

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
