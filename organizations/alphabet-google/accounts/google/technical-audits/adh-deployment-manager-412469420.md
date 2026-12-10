# google/adh-deployment-manager

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/adh-deployment-manager
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-10T12:59:06+00:00

## Project purpose

ADH Deployment Manager is a Python library which simplifies interfacing with ADH REST API by providing a convenient set of wrappers and abstractions. The library provides such capabilities as:

## Why this project is used

ADH Deployment Manager is a Python library which simplifies interfacing with ADH REST API by providing a convenient set of wrappers and abstractions. The library provides such capabilities as:

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: google-api-python-client, google-cloud-bigquery, google_auth_oauthlib, oauth2client, pandas, pyyaml
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: adh_deployment_manager/__init__.py, adh_deployment_manager/adh_service.py, adh_deployment_manager/authenticator.py, adh_deployment_manager/cli/adm.py

## Setup and usage

- Installation: *Back to table of contents*
- Installation: The CLI tool called adm can be installed from pip:
- Installation: pip install adh-deployment-manager
- Getting started: *Back to table of contents*
- Usage: adm [OPTIONS] command subcommand
- Usage: -c path/to/config.yml
- Usage: -q path/to/queries_folder
- Usage: -l path/to/output_folder

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/adh-deployment-manager/blob/main/README.md
- README SHA: e1bcad7ee4593d0b06b87a6d4a712997c9f5e8d1
- Manifests: requirements.txt, setup.py
- Sampled source files: adh_deployment_manager/adh_service.py, adh_deployment_manager/authenticator.py, adh_deployment_manager/cli/adm.py
- Git tree state: captured
- Evidence fingerprint: dd12c4f4966e1e6dd798d7dba11a562e399107474b509f6abf4fb3f8689be5e4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
