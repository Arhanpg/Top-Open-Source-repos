# awslabs/aws-healthomics-tools

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-healthomics-tools
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:19:37+00:00

## Project purpose

SDK and CLI Tools for working with the AWS HealthOmics Service.

## Why this project is used

SDK and CLI Tools for working with the AWS HealthOmics Service.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: bokeh, boto3, boto3-stubs, botocore-stubs, docopt, mypy-boto3-omics, pandas, pillow, pygments, python-dateutil, requests, s3transfer, tornado
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: omics/cli/rerun/__main__.py, omics/cli/run_analyzer/__main__.py, omics/cli/run_dashboard/__main__.py, omics/__init__.py

## Setup and usage

- Installation: AWS HealthOmics Tools is available through pypi. To install, type:
- Installation: pip install aws-healthomics-tools
- Basic Usage: The TransferManager class makes it easy to download files from a AWS HealthOmics reference or read set. By default the files are saved to the current directory, or you can specify a custom location with the directory parameter.
- Basic Usage: from omics.common.omics_file_types import ReadSetFileName, ReferenceFileName, ReadSetFileType
- Basic Usage: from omics.transfer.manager import TransferManager
- Basic Usage: from omics.transfer.config import TransferConfig
- Basic Usage: REFERENCE_STORE_ID = " "
- Basic Usage: SEQUENCE_STORE_ID = " "

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/aws-healthomics-tools/blob/main/README.md
- README SHA: 192f16db0e3c7101cc0746dcc0ccabb538dacaf4
- Manifests: Makefile, pyproject.toml
- Sampled source files: omics/cli/rerun/__main__.py, omics/cli/run_analyzer/__main__.py, omics/cli/run_dashboard/__main__.py
- Git tree state: captured
- Evidence fingerprint: 9179119ab8ee2fd48e7565108cc430bfa56e959bbd0e2ec3dbc6cca55521ddc1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
