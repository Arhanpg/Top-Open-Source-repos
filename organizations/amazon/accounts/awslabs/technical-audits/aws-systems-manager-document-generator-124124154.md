# awslabs/aws-systems-manager-document-generator

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-systems-manager-document-generator
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T00:08:40+00:00

## Project purpose

A library + DSL that allows you to easily define SSM documents and convert you your Python or Bash programs into SSM documents (and optionally - CloudFormation templates, containing those documents).

## Why this project is used

A utility to convert your Python or Bash programs into SSM documents (and optionally - CloudFormation templates, containing those documents).

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/ssm_document_generator/main.py, src/ssm_document_generator/__init__.py, src/ssm_document_generator/build_tools/__init__.py, src/ssm_document_generator/build_tools/ssm_generator.py

## Setup and usage

- Command usage:: usage: main.py [-h] [-cf] [--indent INDENT] input output
- Command usage:: positional arguments:
- Command usage:: input A definition file or a directory containing multiple definition files.
- Command usage:: output Output file or directory. Should match to input (e.g.
- Command usage:: if input is a file - this expected to be a file,
- Command usage:: correspondingly if input is directory - this is
- Command usage:: expected to be a directory).
- Command usage:: -h, --help show this help message and exit

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-systems-manager-document-generator/blob/master/README.md
- README SHA: a8cf6033206ee0de1973cea38b615bb62b0d154c
- Manifests: setup.py
- Sampled source files: src/ssm_document_generator/main.py, src/ssm_document_generator/build_tools/ssm_generator.py
- Git tree state: captured
- Evidence fingerprint: 007baa006e3bf1f9b84ee7fafc7f2f0a2c9cc15be1a205dd10a91804ea7cf7ee

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
