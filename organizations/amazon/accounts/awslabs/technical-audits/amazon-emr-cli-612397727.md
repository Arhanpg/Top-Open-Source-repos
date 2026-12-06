# awslabs/amazon-emr-cli

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-emr-cli
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T02:19:21+00:00

## Project purpose

So we're all working on data pipelines every day, but wouldn't be nice to just hit a button and have our code automatically deployed to staging or test accounts? I thought so, too, thats why I created the EMR CLI (emr) that can help you package and deploy your EMR jobs so you don't have to.

## Why this project is used

A command-line interface for packaging, deploying, and running your EMR Serverless Spark jobs

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, click, importlib-metadata, pandas, pyarrow, pyyaml, rich
- Build/package tools: Docker build configuration, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/emr_cli/config.py, src/emr_cli/deployments/__init__.py, src/emr_cli/deployments/emr_ec2.py, src/emr_cli/deployments/emr_eks.py

## Setup and usage

- Quick Start: You can use the EMR CLI to take a project from nothing to running in EMR Serverless is 2 steps.
- Quick Start: First, let's install the emr command.
- Quick Start: python3 -m pip install -U emr-cli
- Quick Start: > **Note** This tutorial assumes you have already setup EMR Serverless and have an EMR Serverless application, job role, and S3 bucket you can use. If not, you can use the emr bootstrap command.
- Quick Start: 1. Create a sample project
- Quick Start: > 📔 Tip: Use --project-type poetry to create a Poetry project!
- Quick Start: You should now have a sample PySpark project in your scratch directory.
- Quick Start: │ └── extreme_weather.py

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-emr-cli/blob/main/README.md
- README SHA: 068e89451351c48a9b186e1a3cecc724884fde9d
- Manifests: pyproject.toml, requirements.txt, src/emr_cli/templates/poetry/pyproject.toml, src/emr_cli/templates/pyspark/Dockerfile, src/emr_cli/templates/pyspark/pyproject.toml
- Sampled source files: src/emr_cli/config.py, src/emr_cli/deployments/__init__.py, src/emr_cli/deployments/emr_ec2.py, src/emr_cli/deployments/emr_eks.py
- Git tree state: captured
- Evidence fingerprint: 2067b61e39fee774909d69b97782600e4ca933f10a087bf403688dd57aa30bf3

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
