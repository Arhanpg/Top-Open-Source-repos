# aws/sagemaker-hyperpod-cli

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/sagemaker-hyperpod-cli
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:42:57+00:00

## Project purpose

The Amazon SageMaker HyperPod command-line interface (HyperPod CLI) is a tool that helps manage clusters, training jobs, and inference endpoints on the SageMaker HyperPod clusters orchestrated by Amazon EKS.

## Why this project is used

A CLI tool that helps manage training jobs on the SageMaker HyperPod clusters orchestrated by Amazon EKS

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, Go Template
- Frameworks/libraries: Unknown / not established
- Dependency names: autodoc-pydantic, ipykernel, jupyter, linkify-it-py, myst-nb, nbsphinx, pydantic, sphinx, sphinx-book-theme, sphinx-click, sphinx-copybutton, sphinx-design, sphinx-tabs
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/sagemaker/__init__.py, src/sagemaker/hyperpod/__init__.py, src/sagemaker/hyperpod/cli/__init__.py, src/sagemaker/hyperpod/cli/clients/__init__.py

## Setup and usage

- Installation: 1. Make sure that your local python version is 3.8, 3.9, 3.10 or 3.11.
- Installation: 2. Install the sagemaker-hyperpod-cli package.
- Installation: pip install sagemaker-hyperpod
- Installation: 3. Verify if the installation succeeded by running the following command.
- Usage: The HyperPod CLI provides the following commands:

## Limitations and caveats

- Platform Support: SageMaker HyperPod CLI currently supports Linux and MacOS platforms. Windows platform is not supported now.

## Evidence and provenance

- README: https://github.com/aws/sagemaker-hyperpod-cli/blob/main/README.md
- README SHA: b3519cabc840dabc8778494b227bde8ede902a16
- Manifests: pyproject.toml, setup.py, doc/Makefile, doc/requirements.txt, hyperpod-cluster-stack-template/pyproject.toml, hyperpod-custom-inference-template/pyproject.toml
- Sampled source files: src/sagemaker/hyperpod/__init__.py, src/sagemaker/hyperpod/cli/__init__.py, src/sagemaker/hyperpod/cli/clients/__init__.py
- Git tree state: captured
- Evidence fingerprint: 55bebbddb6c3bdc0846278387aa4d71441bdd43f29190ca88f3544d0564a75a7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
