# aws-samples/amazon-ec2-cloudwatch-alarms-sls

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-ec2-cloudwatch-alarms-sls
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T23:59:00+00:00

## Project purpose

This project creates a centralized API for creating/deleting EC2 CloudWatch alarms on EC2 Instance Metrics in a multi-account AWS Organizations implementation. CloudWatch Alarms can be created/deleted by the API on following EC2 metrics:

## Why this project is used

This project creates a centralized API for creating/deleting EC2 CloudWatch alarms on EC2 Instance Metrics in a multi-account AWS Organizations implementation. CloudWatch Alarms can be created/deleted by the API on following EC2 metrics:

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Gherkin, Jinja
- Frameworks/libraries: Unknown / not established
- Dependency names: certifi, charset-normalizer, click, decorator, flask, idna, importlib-metadata, itsdangerous, jinja2, markupsafe, py, pytz, requests, retry, serverless-prune-plugin, serverless-pseudo-parameters, serverless-python-requirements, serverless-ssm-publish, serverless-stack-output, typing-extensions, urllib3, werkzeug, zipp
- Build/package tools: npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: __init__.py, sls/ec2_alarms_api/__init__.py, sls/ec2_alarms_api/common_bdd/__init__.py, sls/ec2_alarms_api/common_bdd/alarms_setup.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-ec2-cloudwatch-alarms-sls/blob/main/README.md
- README SHA: e4f4eb4c9f60dcb28b46bb9e9f94c1234cbcc8d4
- Manifests: package.json, requirements.txt
- Sampled source files: sls/ec2_alarms_api/common_bdd/__init__.py, sls/ec2_alarms_api/common_bdd/alarms_setup.py
- Git tree state: captured
- Evidence fingerprint: 51b0eaf54d32a0d87e69b7edb5994e7593169bbec5282c752a9258f73c745e7d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
