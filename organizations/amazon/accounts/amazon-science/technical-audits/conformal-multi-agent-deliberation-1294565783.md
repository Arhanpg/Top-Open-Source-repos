# amazon-science/conformal-multi-agent-deliberation

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/conformal-multi-agent-deliberation
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-16T22:01:03+00:00

## Project purpose

This repository contains the research implementation for conformal calibration of multi-agent language model deliberation. The framework aggregates verbalized confidence distributions across agents and debate rounds, then uses split conformal prediction to construct prediction sets for selective automation or human escalation.

## Why this project is used

This repository contains the research implementation for conformal calibration of multi-agent language model deliberation. The framework aggregates verbalized confidence distributions across agents and debate rounds, then uses split conformal prediction to construct prediction sets for selective automation or human escalation.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, datasets, numpy, pandas
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.py, config.py, run_evaluation.py, single_agent_eval.sh

## Setup and usage

- Installation: Create a virtual environment and install the dependencies:
- Installation: source .venv/bin/activate
- Installation: python -m pip install --upgrade pip
- Installation: python -m pip install -r requirements.txt
- Installation: Model inference uses the Amazon Bedrock Converse API. Configure AWS credentials
- Installation: through a standard AWS SDK credential provider and enable the selected models
- Installation: in the configured region. Model aliases and Bedrock model IDs are defined in

## Limitations and caveats

- Security: See CONTRIBUTING for information
- Security: about reporting security issues.

## Evidence and provenance

- README: https://github.com/amazon-science/conformal-multi-agent-deliberation/blob/main/README.md
- README SHA: cf82bcbc6557a02f2c0e9c871c38d7656a06b3cd
- Manifests: requirements.txt
- Sampled source files: main.py, config.py, run_evaluation.py, single_agent_eval.sh
- Git tree state: captured
- Evidence fingerprint: 6c7ea6adabdf79ec8621b5e0c223d12869eb1012b8b5b7b4baf7654aa5318f97

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
