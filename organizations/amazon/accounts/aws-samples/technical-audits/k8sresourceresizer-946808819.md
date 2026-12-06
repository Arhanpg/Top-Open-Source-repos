# aws-samples/K8sResourceResizer

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/K8sResourceResizer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T09:43:49+00:00

## Project purpose

A tool that optimizes Kubernetes resource limits and requests based on historical usage patterns.

## Why this project is used

K8s Limits Auto Resizer A tool for automatically optimizing Kubernetes resource limits and requests based on historical usage patterns.

## Core features

- Prophet, Ensemble, and Time-aware prediction strategies: Prophet, Ensemble, and Time-aware prediction strategies
  - Evidence: README.md#Features
- Historical analysis with configurable time windows: Historical analysis with configurable time windows
  - Evidence: README.md#Features
- Business hours awareness: Business hours awareness
  - Evidence: README.md#Features
- Trend detection and analysis: Trend detection and analysis
  - Evidence: README.md#Features
- Amazon Managed Prometheus (AMP) integration: Amazon Managed Prometheus (AMP) integration
  - Evidence: README.md#Features
- ArgoCD integration for GitOps workflows: ArgoCD integration for GitOps workflows
  - Evidence: README.md#Features

## Technology stack

- Languages: Python, HCL, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Cython, boto3, click, cmdstanpy, gitpython, loguru, matplotlib, numpy, pandas, pmdarima, prometheus_api_client, prophet, pyinstaller, python-dotenv, pyyaml, requests, requests-aws4auth, ruamel-yaml, scikit-learn, scipy, setuptools, statsmodels
- Build/package tools: Docker build configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: K8sResourceResizer/Src/main.py, K8sResourceResizer/Src/__init__.py, K8sResourceResizer/Src/amp_client.py, K8sResourceResizer/Src/argocd_client.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/K8sResourceResizer/blob/main/README.md
- README SHA: 777f228de04665f305436a92f974f5a4666178a9
- Manifests: K8sResourceResizer/pyproject.toml, K8sResourceResizer/Docker/Dockerfile
- Sampled source files: K8sResourceResizer/Src/main.py, K8sResourceResizer/Src/__init__.py, K8sResourceResizer/Src/amp_client.py, K8sResourceResizer/Src/argocd_client.py
- Git tree state: captured
- Evidence fingerprint: 0e3ddf632c7a2ec6c72d46949c6085768c8ea0da0e19a4b81b1c64ce48e8c7ec

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
