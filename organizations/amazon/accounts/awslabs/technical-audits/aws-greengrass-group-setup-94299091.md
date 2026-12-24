# awslabs/aws-greengrass-group-setup

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-greengrass-group-setup
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T20:11:55+00:00

## Project purpose

Greengrass **gg_group_setup** is an example file-driven approach to the creation of an entire AWS Greengrass group.

## Why this project is used

File-driven creation of an entire AWS Greengrass group

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, fire
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: gg_group_setup/__init__.py, gg_group_setup/cmd.py, gg_group_setup/group.py, gg_group_setup/mock_device.py

## Setup and usage

- Installation: The quickest way to get gg_group_setup is to install the latest stable version via pip.
- Installation: pip install gg-group-setup
- Installation: After installation, for command line help type:
- Installation: gg_group_setup create -- --help
- Installation: gg_group_setup deploy -- --help
- Installation: gg_group_setup create-core -- --help
- Installation: gg_group_setup create-devices -- --help
- Installation: gg_group_setup clean-core -- --help

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-greengrass-group-setup/blob/master/README.md
- README SHA: 98fa147e2ec1d767d71e7bd26a991a8a59b7207c
- Manifests: requirements.txt, setup.py
- Sampled source files: gg_group_setup/__init__.py, gg_group_setup/cmd.py, gg_group_setup/group.py, gg_group_setup/mock_device.py
- Git tree state: captured
- Evidence fingerprint: 00fbfb2cb6a6b25db2081382be288d3f4ed79e2a913d59ec5ac2721c2276f95d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
