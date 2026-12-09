# Azure/AzFilesAutoValidator

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/AzFilesAutoValidator
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T19:31:36+00:00

## Project purpose

The **AzNFS marketplace validation pipeline**. It discovers new Azure Marketplace Linux images, checks whether the AzNFS package is published for them on PMC **production**, validates that the package actually installs and works on each distro with **LISA**, and records a per-distro support decision — all unattended on a self-hosted runner.

## Why this project is used

To gain access, please finish setting up this repository now at:

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: PyYAML, azure-communication-email, azure-identity, azure-mgmt-compute, requests
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/phase2/__init__.py, src/phase2/orchestrator.py, src/phase2/pmc_packages.py, src/phase2/run.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Phase 2 — the three gates and the AzNFS support policy: For each image Phase 2 walks the version-indexed PMC prod layout. Phase 2 only
- Phase 2 — the three gates and the AzNFS support policy: ever writes three states to the DB — unknown, known_supported,
- Phase 2 — the three gates and the AzNFS support policy: known_unsupported. pending_publish appears as a label in the summary e-mail;
- Phase 2 — the three gates and the AzNFS support policy: no code writes it today, but Phase 2 re-queues any row found in that state. A
- Phase 2 — the three gates and the AzNFS support policy: legacy pending_validation state was written by an older version; those rows are
- Phase 2 — the three gates and the AzNFS support policy: released back to unknown on the next run.
- Phase 2 — the three gates and the AzNFS support policy: 1. **Gate 1 — repo exists?** GET / / /prod/ returns 200. If not,
- Phase 2 — the three gates and the AzNFS support policy: the release is stored known_unsupported (reason: *prod repo is missing*).

## Evidence and provenance

- README: https://github.com/Azure/AzFilesAutoValidator/blob/master/README.md
- README SHA: b85e11cba72ab23dbdd0a1538ed5f71233ffc2ce
- Manifests: pyproject.toml, requirements.txt
- Sampled source files: src/phase2/orchestrator.py, src/phase2/pmc_packages.py, src/phase2/run.py
- Git tree state: captured
- Evidence fingerprint: 0572c9f61a1f88852c01be82ca00b744fb5cdc90e09dbedf5ad0be259909a763

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
