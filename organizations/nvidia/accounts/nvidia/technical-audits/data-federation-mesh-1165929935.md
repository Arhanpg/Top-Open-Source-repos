# NVIDIA/data-federation-mesh

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/data-federation-mesh
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T20:27:00+00:00

## Project purpose

SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved. SPDX-License-Identifier: Apache-2.0

## Why this project is used

Python-based framework designed to facilitate creation and orchestration of complex workflows processing data coming from various distributed sources, and streaming those data into applications.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Jupyter Notebook, Jinja, Shell, Dockerfile, Go Template
- Frameworks/libraries: Unknown / not established
- Dependency names: appdirs, bottleneck, cartopy, click, datamodel-code-generator, earth2studio, fsspec, gcsfs, gitpython, herbie-data, hypothesis, intake-esgf, jinja2, metpy, netCDF4, nv-dfm-core, nv-dfm-lib-common, nvflare, nvidia-physicsnemo, pandera, pillow, pooch, pydantic, pyproj, pytz, rioxarray, ruamel-yaml, scipy, sh, typing-extensions, universal-pathlib, xarray, zarr
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: packages/nv-dfm-core/nv_dfm_core/cli/main.py, packages/nv-dfm-core/nv_dfm_core/cli/core/_completion.py, packages/nv-dfm-core/nv_dfm_core/cli/core/_context.py, packages/nv-dfm-core/nv_dfm_core/cli/core/_flare_poc.py

## Setup and usage

- Installation from PyPI: Core/common support Python 3.10–3.12; the weather library and full source workspace require Python 3.12. Use Python 3.12 for all tutorials.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/data-federation-mesh/blob/main/README.md
- README SHA: c44cb9c01be205f176a9ab30b92838878331ccff
- Manifests: pyproject.toml, packages/nv-dfm-core/pyproject.toml, packages/nv-dfm-lib-common/pyproject.toml, packages/nv-dfm-lib-weather/pyproject.toml, tutorials/example-fed/pyproject.toml, tutorials/startup-fed/{{cookiecutter.project_name}}/pyproject.toml
- Sampled source files: packages/nv-dfm-core/nv_dfm_core/cli/main.py, packages/nv-dfm-core/nv_dfm_core/cli/core/_completion.py, packages/nv-dfm-core/nv_dfm_core/cli/core/_context.py, packages/nv-dfm-core/nv_dfm_core/cli/core/_flare_poc.py
- Git tree state: captured
- Evidence fingerprint: cdc312cd19c81422be82acc2c85206e0c62c787b46a0c8fa0cbd3e53b762897b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
