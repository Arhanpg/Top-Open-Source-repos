# aws/nova-prompt-optimizer

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/nova-prompt-optimizer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:31:04+00:00

## Project purpose

A Python SDK for optimizing prompts for Amazon Nova and other models deployed on AWS.

## Why this project is used

A Python SDK for optimizing prompts for Amazon Nova Models.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, boto3-stubs, botocore, dspy, h11, jinja2, numpy, setuptools, urllib3, virtualenv
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/amzn_nova_prompt_optimizer/__init__.py, src/amzn_nova_prompt_optimizer/__version__.py, src/amzn_nova_prompt_optimizer/core/__init__.py, src/amzn_nova_prompt_optimizer/core/evaluation/__init__.py

## Setup and usage

- Installation: Install the library using
- Installation: pip3 install nova-prompt-optimizer
- 🚀 Quick Start: SageMaker Endpoints: Optimize prompts for models deployed on Amazon SageMaker in just a few steps:
- Example Usage: from amzn_nova_prompt_optimizer.core.input_adapters.dataset_adapter import JSONDatasetAdapter
- Example Usage: input_columns = {"input"}
- Example Usage: output_columns = {"answer"}
- Example Usage: dataset_adapter = JSONDatasetAdapter(input_columns, output_columns)

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/nova-prompt-optimizer/blob/main/README.md
- README SHA: b3735b0066034c0cb59fad836ec8c73bd5df49e3
- Manifests: pyproject.toml, requirements.txt
- Sampled source files: src/amzn_nova_prompt_optimizer/__init__.py, src/amzn_nova_prompt_optimizer/__version__.py, src/amzn_nova_prompt_optimizer/core/evaluation/__init__.py
- Git tree state: captured
- Evidence fingerprint: 1150c4f9335d3f393375394e190a53b54655cc037d03afc5d52ffc5730eda0df

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
