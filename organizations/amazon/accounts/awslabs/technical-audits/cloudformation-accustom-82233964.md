# awslabs/cloudformation-accustom

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/cloudformation-accustom
- Default branch: stable
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T21:01:51+00:00

## Project purpose

CloudFormation Accustom is a library for responding to Custom Resources in AWS CloudFormation using the decorator pattern.

## Why this project is used

Accustom is a library for responding to Custom Resources in AWS CloudFormation using the decorator pattern.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, botocore, requests, typing-extensions
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/accustom/__init__.py, src/accustom/constants.py, src/accustom/decorators.py, src/accustom/Exceptions/__init__.py

## Setup and usage

- Installation: CloudFormation Accustom can be found under PyPI at
- Installation: https://pypi.python.org/pypi/accustom.
- Installation: python3 -m pip install accustom
- Installation: To create a Lambda Code Bundle in Zip Format with CloudFormation Accustom and dependencies (including requests),
- Installation: create a directory with only your code in it and run the following. Alternatively you can create a Lambda Layer with
- Installation: CloudFormation Accustom and dependencies installed and use that as your base layer for custom resources.
- Installation: python3 -m pip install accustom -t .
- Quickstart: The quickest way to use this library is to use the standalone decorator @accustom.sdecorator, in a Lambda function.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/cloudformation-accustom/blob/stable/README.md
- README SHA: 75df9336720510d4886db519325af5ba6eb40d09
- Manifests: pyproject.toml, tests/int/Makefile
- Sampled source files: src/accustom/__init__.py, src/accustom/constants.py, src/accustom/decorators.py, src/accustom/Exceptions/__init__.py
- Git tree state: captured
- Evidence fingerprint: 6c0c3f5762f60f58538594b673f79051de77afbcdfdbb4d972bb7ce6251df8df

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
