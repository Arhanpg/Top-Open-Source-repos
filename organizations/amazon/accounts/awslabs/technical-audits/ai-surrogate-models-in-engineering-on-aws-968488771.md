# awslabs/ai-surrogate-models-in-engineering-on-aws

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/ai-surrogate-models-in-engineering-on-aws
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-03T14:31:28+00:00

## Project purpose

AI Surrogate Models in Engineering on AWS (project name: ML for Simulation Toolkit or MLSimKit) is a Python library that enables engineers to use machine learning models for near real-time predictions of physics-based simulations. By training models on existing simulation data, MLSimKit allows for rapid design iterations without the computational expense of traditional simulations.

## Why this project is used

AI Surrogate Models in Engineering on AWS (project name: ML for Simulation Toolkit or MLSimKit) is a Python library that enables engineers to use machine learning models for near real-time predictions of physics-based simulations. By training models on existing simulation data, MLSimKit allows for rapid design iterations without the computational expense of traditional simulations.

## Core features

- **KPI Prediction**: Predict key performance indicators (e.g., drag coefficient, lift coefficient) directly from geometries: **KPI Prediction**: Predict key performance indicators (e.g., drag coefficient, lift coefficient) directly from geometries
  - Evidence: README.md#Key Features
- **Slice Prediction**: Generate 2D cross-sectional slices of flow fields from 3D geometries: **Slice Prediction**: Generate 2D cross-sectional slices of flow fields from 3D geometries
  - Evidence: README.md#Key Features
- **Surface Variable Prediction**: Predict surface properties (e.g., pressure, wall shear stress) on 3D geometries: **Surface Variable Prediction**: Predict surface properties (e.g., pressure, wall shear stress) on 3D geometries
  - Evidence: README.md#Key Features

## Technology stack

- Languages: Python, Shell, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: accelerate, build, click, gunicorn, huggingface-hub, jinja2, matplotlib, mlflow, myst-parser, numpy, opencv-python, pandas, pydantic, pytest, pytest-cov, pytest-mock, pyvista, pyyaml, ruff, scikit-learn, setuptools_scm, sphinx, torch, torch-geometric, torch-summary, torchmetrics, torchvision, tqdm, trimesh, vtk, werkzeug
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/mlsimkit/common/cli.py, src/mlsimkit/common/schema/cli.py, src/mlsimkit/learn/cli.py, src/mlsimkit/learn/example_use_case/cli.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/ai-surrogate-models-in-engineering-on-aws/blob/main/README.md
- README SHA: 52c5370409a7b8371c5e36326f558af77e626992
- Manifests: Makefile, pyproject.toml, docs/Makefile
- Sampled source files: src/mlsimkit/common/cli.py, src/mlsimkit/common/schema/cli.py, src/mlsimkit/learn/cli.py, src/mlsimkit/learn/example_use_case/cli.py
- Git tree state: captured
- Evidence fingerprint: 904a39ccd47a1eb74ebc021cf20fe39bfd26f3344c0aff65a697aaad697d1912

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
