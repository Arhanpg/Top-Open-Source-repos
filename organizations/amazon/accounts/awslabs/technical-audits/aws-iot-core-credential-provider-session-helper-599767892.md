# awslabs/aws-iot-core-credential-provider-session-helper

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-iot-core-credential-provider-session-helper
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:37:09+00:00

## Project purpose

**NOTE**: This repository is no longer supported or updated by GitHub. If you wish to continue to develop this code yourself, we recommend you fork it. Current published PyPI packages are still available, but are not being updated. A similar archive/deprecation notice is present there also.

## Why this project is used

This package provides an easy way to create a refreshable Boto3 Session using the AWS IoT Core credential provider.

## Core features

- Automatic refresh of Boto3 credentials through requests to the AWS IoT Core credential provider. No need to manage or maintain refresh times.: Automatic refresh of Boto3 credentials through requests to the AWS IoT Core credential provider. No need to manage or maintain refresh times.
  - Evidence: README.md#Features
- Uses the underlying AWS CRT Python bindings for querying the credential provider instead of the Python standard library. This provides support for both certific: Uses the underlying AWS CRT Python bindings for querying the credential provider instead of the Python standard library. This provides support for both certificate and private keys as files _or_ as environment variables.
  - Evidence: README.md#Features
- Extensible to using other TLS methods such as PKCS#11 hardware security modules (see Advanced section).: Extensible to using other TLS methods such as PKCS#11 hardware security modules (see Advanced section).
  - Evidence: README.md#Features
- Only requires four function calls to create a session helper, Boto3 session, Boto3 client, and then client API calls.: Only requires four function calls to create a session helper, Boto3 session, Boto3 client, and then client API calls.
  - Evidence: README.md#Features

## Technology stack

- Languages: Python, Dockerfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Pygments, awscrt, black, boto3, botocore, coverage, darglint, flake8, flake8-bandit, flake8-bugbear, flake8-docstrings, flake8-rst-docstrings, furo, isort, mypy, myst-parser, myst_parser, pep8-naming, pre-commit, pre-commit-hooks, pytest, pyupgrade, sphinx, sphinx-autobuild, sphinx-click, typeguard, typing-extensions, urllib3, xdoctest
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/awsiot_credentialhelper/__init__.py, src/awsiot_credentialhelper/boto3_session.py, docker/hsm_linux/entrypoint.sh, docker/hsm_linux/hsm_validate.py

## Setup and usage

- Installation: You can install _AWS IoT Core Credential Provider Session Helper_ via [pip] from [PyPI]:
- Installation: python3 -m pip install awsiot-credentialhelper
- Usage: Prior to use, ensure all cloud-side resources for IAM and AWS IoT Core have been properly created and configured. Then, with the AWS IoT registered X.509 certificate and corresponding private key (e.g., iot_thing.pem and iot_thing.pem.key), you can create and use the helper as follows:
- Usage: from awsiot_credentialhelper.boto3_session import Boto3SessionProvider

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-iot-core-credential-provider-session-helper/blob/main/README.md
- README SHA: aeaef3a9f5e27ad0e30ee8151c79ff38f9534767
- Manifests: pyproject.toml, docs/requirements.txt
- Sampled source files: src/awsiot_credentialhelper/__init__.py, src/awsiot_credentialhelper/boto3_session.py, docker/hsm_linux/entrypoint.sh, docker/hsm_linux/hsm_validate.py
- Git tree state: captured
- Evidence fingerprint: f37ef62c2d34de23616843212d7e175917d2e5f896d3a03aa1d36285b8a61507

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
