# SAP/hr-request-data-set

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/hr-request-data-set
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T19:10:20+00:00

## Project purpose

The objective of this project is to generate synthetic tickets sent from employees to the HR department. The goal is not to create tickets that are recognizable from real ones, but to create a dataset that can be used for training Machine Learning models respecting the GDPR. The tickets are created starting from real open data, which is generalized to respect privacy.

## Why this project is used

Synthetic HR text requests from employees to employers, created using Open Data information about salaries, sick leaves etc to contain realistic information, generated using GPT-J.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: ticket_generation/src/df_provider/__init__.py, ticket_generation/src/df_provider/absenteeism_df_provider.py, ticket_generation/src/df_provider/complaint_df_provider.py, ticket_generation/src/df_provider/df_provider.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP/hr-request-data-set/blob/main/README.md
- README SHA: f330da90ab211814e57876b41314e006fa0aa9c1
- Manifests: Dockerfile, requirements.txt
- Sampled source files: ticket_generation/src/df_provider/__init__.py, ticket_generation/src/df_provider/absenteeism_df_provider.py, ticket_generation/src/df_provider/complaint_df_provider.py, ticket_generation/src/df_provider/df_provider.py
- Git tree state: captured
- Evidence fingerprint: 11bb351d9a790316fb6129744905f9a7057dd2e748057d8ae5970bfc9767d670

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
