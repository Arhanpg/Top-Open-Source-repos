# aws-observability/cloudwatch-omni-experiments-sdk-python

- Company: Amazon
- Account: aws-observability
- Repository: https://github.com/aws-observability/cloudwatch-omni-experiments-sdk-python
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-07T02:22:17+00:00

## Project purpose

Test an agent against a dataset, score it with Amazon Bedrock AgentCore evaluators, and record the run in CloudWatch Omni Experiments. The service decides pass or fail, and the experiments CLI exits with that verdict, so a CI job can gate on it.

## Why this project is used

Test an agent against a dataset, score it with Amazon Bedrock AgentCore evaluators, and record the run in CloudWatch Omni Experiments. The service decides pass or fail, and the experiments CLI exits with that verdict, so a CI job can gate on it.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: bedrock-agentcore, boto3, botocore, pyyaml
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/omni_experiments/__main__.py, src/omni_experiments/cli.py, src/omni_experiments/__init__.py, src/omni_experiments/_terminal.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-observability/cloudwatch-omni-experiments-sdk-python/blob/main/README.md
- README SHA: 948be8bc72a1fa7c76f3678497c6c35896c68431
- Manifests: pyproject.toml
- Sampled source files: src/omni_experiments/__main__.py, src/omni_experiments/cli.py, src/omni_experiments/__init__.py, src/omni_experiments/_terminal.py
- Git tree state: captured
- Evidence fingerprint: f4e1d82aa203cd94537a5be802fc8b385c8e4d4fee34018ec9525652da938150

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
