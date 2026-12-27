# google/cloud-forensics-utils

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/cloud-forensics-utils
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T00:06:57+00:00

## Project purpose

This repository contains some tools to be used by forensics teams to collect evidence from cloud platforms. Currently, Google Cloud Platform, Microsoft Azure, and Amazon Web Services are supported.

## Why this project is used

Python library to carry out DFIR analysis on the Cloud

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: azure-common, azure-core, azure-identity, azure-mgmt-compute, azure-mgmt-monitor, azure-mgmt-network, azure-mgmt-reservations, azure-mgmt-resource, azure-mgmt-storage, azure-storage-blob, boto3, botocore, google-api-core, google-api-python-client, google-auth, httplib2, kubernetes, msrest, msrestazure, netaddr, pycryptodome, pyjwt, pyopenssl, recommonmark, requests, setuptools, sphinx, sphinx-autodoc-typehints, sphinx-rtd-theme, sshpubkeys, urllib3
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: tools/cli.py, config/linux/jenkins_libcloudforensics_install.sh, libcloudforensics/__init__.py, libcloudforensics/errors.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/cloud-forensics-utils/blob/main/README.md
- README SHA: 18151b742902815d386fa80adce4d275cdfc264d
- Manifests: pyproject.toml, setup.py, docs/Makefile, docs/requirements.txt
- Sampled source files: tools/cli.py, config/linux/jenkins_libcloudforensics_install.sh, libcloudforensics/__init__.py, libcloudforensics/errors.py
- Git tree state: captured
- Evidence fingerprint: 67d0bf1c80d9adf5fb35aa15b33c0d03d1560b715fa94924c66351ccd01874fe

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
