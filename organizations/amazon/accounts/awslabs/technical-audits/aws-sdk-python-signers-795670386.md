# awslabs/aws-sdk-python-signers

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-sdk-python-signers
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T19:00:22+00:00

## Project purpose

> [!IMPORTANT] > This repository is no longer maintained. The project has been moved to Smithy Python where you can find the latest releases of aws-sdk-signers.

## Why this project is used

DEPRECATED - AWS SDK Python Signers provides stand-alone SigV4 signing functionality.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/aws_sdk_signers/__init__.py, src/aws_sdk_signers/_http.py, src/aws_sdk_signers/_identity.py, src/aws_sdk_signers/_io.py

## Setup and usage

- Getting Started: Currently, the aws-sdk-signers module provides two high level signers,
- Getting Started: AsyncSigV4Signer and SigV4Signer.
- Getting Started: Both of these signers takes three inputs to their primary sign method.
- Getting Started: * A **SigV4SigningProperties** object defining:
- Getting Started: * The service for the request,
- Getting Started: * The intended AWS region (e.g. us-west-2),
- Getting Started: * An optional date that will be auto-populated with the current time if not supplied,
- Getting Started: * An optional boolean, payload_signing_enabled to toggle payload signing. True by default.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/aws-sdk-python-signers/blob/main/README.md
- README SHA: 73ca10da90cbc1fb59655814a541d62db56d3b6d
- Manifests: pyproject.toml
- Sampled source files: src/aws_sdk_signers/__init__.py, src/aws_sdk_signers/_http.py, src/aws_sdk_signers/_identity.py, src/aws_sdk_signers/_io.py
- Git tree state: captured
- Evidence fingerprint: 4cc4926d063f2a5927f63e1aa8a4263aa8f0bb5bdd20c5990b3715f5a1a8d0c8

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
