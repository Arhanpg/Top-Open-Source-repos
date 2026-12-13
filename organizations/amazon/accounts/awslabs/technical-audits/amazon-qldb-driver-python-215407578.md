# awslabs/amazon-qldb-driver-python

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-qldb-driver-python
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-13T08:48:22+00:00

## Project purpose

This is the Python driver for Amazon Quantum Ledger Database (QLDB), which allows Python developers to write software that makes use of Amazon QLDB.

## Why this project is used

A Python implementation of a driver for Amazon QLDB.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: amazon.ion, boto3, botocore, ionhash, pytest, pytest-cov, pytest-subtests
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: __init__.py, pyqldb/__init__.py, pyqldb/communication/__init__.py, pyqldb/communication/session_client.py

## Setup and usage

- Getting Started: Please see the Quickstart guide for the Amazon QLDB Driver for Python.
- Getting Started: First, install the driver using pip:
- Getting Started: Then from a Python interpreter, call the driver and specify the ledger name:
- Getting Started: from pyqldb.driver.qldb_driver import QldbDriver
- Getting Started: qldb_driver = QldbDriver(ledger_name='test-ledger')
- Getting Started: for table in qldb_driver.list_tables():

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-qldb-driver-python/blob/master/README.md
- README SHA: 9f5b98f4451a6d385f58b2cead28a087d1c04b8d
- Manifests: requirements.txt, setup.py, docs/Makefile
- Sampled source files: __init__.py, pyqldb/__init__.py, pyqldb/communication/__init__.py, pyqldb/communication/session_client.py
- Git tree state: captured
- Evidence fingerprint: 53f2305d47ab018265abe9464da881ea925d152ca07724987875f60a3347adab

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
