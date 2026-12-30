# aws/aws-sdk-python

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-sdk-python
- Default branch: develop
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T21:10:56+00:00

## Project purpose

[apache-badge]: https://img.shields.io/badge/license-APACHE2-blue.svg [apache-url]: https://github.com/aws/aws-sdk-python/blob/main/LICENSE

## Why this project is used

AWS SDK for Python v4

## Core features

- **Synchronous and asynchronous clients**: Each service package provides a synchronous client and an asynchronous client that uses asyncio for non-blocking opera: **Synchronous and asynchronous clients**: Each service package provides a synchronous client and an asynchronous client that uses asyncio for non-blocking operations and concurrent I/O.
  - Evidence: README.md#Key features
- **Modular packages**: Each service client is available as a separate package, ensuring you only install services you need.: **Modular packages**: Each service client is available as a separate package, ensuring you only install services you need.
  - Evidence: README.md#Key features
- **Bidirectional streaming**: Supported asynchronous clients can send and receive event streams concurrently over HTTP/2.: **Bidirectional streaming**: Supported asynchronous clients can send and receive event streams concurrently over HTTP/2.
  - Evidence: README.md#Key features
- **Generated types**: Every client, operation, and request and response model ships with type annotations and API documentation, so type checkers catch invalid r: **Generated types**: Every client, operation, and request and response model ships with type annotations and API documentation, so type checkers catch invalid requests before your code runs.
  - Evidence: README.md#Key features
- **Keyword and dictionary inputs**: Operations accept request parameters as keyword arguments, as a dictionary, or as a typed input model.: **Keyword and dictionary inputs**: Operations accept request parameters as keyword arguments, as a dictionary, or as a typed input model.
  - Evidence: README.md#Key features

## Technology stack

- Languages: Python, Java, Makefile, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: smithy-aws-core, smithy-core, smithy-http
- Build/package tools: Gradle Kotlin build file, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: clients/aws-sdk-abuse-signal/src/aws_sdk_abuse_signal/__init__.py, clients/aws-sdk-abuse-signal/src/aws_sdk_abuse_signal/_private/__init__.py, clients/aws-sdk-abuse-signal/src/aws_sdk_abuse_signal/_private/endpoints.py, clients/aws-sdk-abuse-signal/src/aws_sdk_abuse_signal/_private/schemas.py

## Setup and usage

- Installation: The SDK requires Python 3.12 or later. For example, the following command
- Installation: installs the Amazon S3 and Amazon Bedrock Runtime clients:
- Installation: python -m pip install aws-sdk-s3 aws-sdk-bedrock-runtime
- Installation: To install several clients at compatible versions, select them as extras of the
- Installation: aws-sdk-python meta-package, which installs only the clients that you select:
- Installation: python -m pip install "aws-sdk-python[s3,bedrock-runtime]"
- Quick start: First, create a virtual environment to keep this project's packages separate
- Quick start: from other Python projects, and activate it:

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/aws-sdk-python/blob/develop/README.md
- README SHA: ff999d798b50acd7b421753b6f48671ca5412392
- Manifests: Makefile, codegen/build.gradle.kts, clients/aws-sdk-abuse-signal/pyproject.toml, clients/aws-sdk-accessanalyzer/pyproject.toml, clients/aws-sdk-account-access-runtime/pyproject.toml, clients/aws-sdk-account-access/pyproject.toml
- Sampled source files: clients/aws-sdk-abuse-signal/src/aws_sdk_abuse_signal/__init__.py, clients/aws-sdk-abuse-signal/src/aws_sdk_abuse_signal/_private/__init__.py, clients/aws-sdk-abuse-signal/src/aws_sdk_abuse_signal/_private/endpoints.py, clients/aws-sdk-abuse-signal/src/aws_sdk_abuse_signal/_private/schemas.py
- Git tree state: captured
- Evidence fingerprint: 0759afaa66c2e9055018c862d8b7cf7b731c8b1b5a8e8696f38ce9dacf7596ff

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
