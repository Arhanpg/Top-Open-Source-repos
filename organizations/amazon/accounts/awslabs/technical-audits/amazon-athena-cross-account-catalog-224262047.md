# awslabs/amazon-athena-cross-account-catalog

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-athena-cross-account-catalog
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-04T12:52:25+00:00

## Project purpose

🌉 ~~Reference implementation for granting cross-account AWS Glue Data Catalog access from Amazon Athena~~

## Why this project is used

🌉 Reference implementation for granting cross-account AWS Glue Data Catalog access from Amazon Athena

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: six, thrift
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: heracles/__init__.py, heracles/clients/__init__.py, heracles/clients/glue.py, heracles/clients/s3.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Limitations: Read only: The currently implementation only implements the necessary functions for read only access as we assume the centralized data catalog is managed by a central team as well.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-athena-cross-account-catalog/blob/master/README.md
- README SHA: 7026fef305c29d6632e32434b8bc4c5ebbae69ef
- Manifests: Dockerfile, Makefile, requirements.txt
- Sampled source files: heracles/clients/glue.py, heracles/clients/s3.py
- Git tree state: captured
- Evidence fingerprint: d659a374fef4cdb8970d0c00b0b1702e6a2fe64f660d654b0dd131b641985e28

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
