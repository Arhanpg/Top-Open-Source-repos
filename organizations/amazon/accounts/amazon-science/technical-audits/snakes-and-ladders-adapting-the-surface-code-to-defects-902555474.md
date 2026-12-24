# amazon-science/snakes_and_ladders_adapting_the_surface_code_to_defects

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/snakes_and_ladders_adapting_the_surface_code_to_defects
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:14:42+00:00

## Project purpose

This package provides tools to adapt surface code patches to the presence of non-operational qubits and gates. Based on a list of defective components, the code will define stabilizers, build stim circuits, and simulate them to get logical error rates. We used these tools to generate the code patches for the manuscript Snakes and Ladders: Adapting the surface code to defects''.

## Why this project is used

Tools to build STIM circuits for the rotated surface code in presence of non-operational qubits and gates.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: deprecated, ipython, nbformat, networkx, numpy, pandas, plotly, pymatching, qiskit, qiskit-aer, shapely, sinter
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: defects_module/__init__.py, defects_module/base.py, defects_module/code_library.py, defects_module/defect_strategies/__init__.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: This repo won’t be updated in order to reproduce results as they appear in the paper.

## Evidence and provenance

- README: https://github.com/amazon-science/snakes_and_ladders_adapting_the_surface_code_to_defects/blob/main/README.md
- README SHA: d184458babe06cf315bbfa27fc3b29c83ff81070
- Manifests: pyproject.toml
- Sampled source files: defects_module/__init__.py, defects_module/base.py, defects_module/code_library.py, defects_module/defect_strategies/__init__.py
- Git tree state: captured
- Evidence fingerprint: 868c757d4fb7e2952b580c14b7f4fad5a483c20888fd31e7ac9176d8fd4e4c21

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
