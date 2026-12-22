# NVIDIA/auto-ontology-eval

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/auto-ontology-eval
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T09:30:45+00:00

## Project purpose

Measures how much an Auto-Ontology ontology improves text-to-SQL accuracy, on public benchmarks and on your own data.

## Why this project is used

LLM-powered Text-to-SQL evaluation toolkit: schema ingestion, retrieval eval, and standalone SQL judge/re-scorer.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: auto-ontology-server, datasets, huggingface-hub, matplotlib, mysql-connector-python, nemo-gym, psycopg, sqlglot
- Build/package tools: Docker build configuration, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: auto_ontology_eval/bird_interact/server.py, main.py, resources_servers/auto_ontology_sql/app.py, resources_servers/schema_only_sql/app.py

## Setup and usage

- Quickstart: This runs the full comparison on Wide World Importers, Microsoft's sample sales
- Quickstart: database, which ships with this repository.
- Quickstart: - uv, which installs the required Python 3.13
- Quickstart: - A Postgres server with pgvector for Auto-Ontology's catalog. Auto-Ontology's
- Quickstart: Docker Compose provides one: in an
- Quickstart: auto-ontology checkout, run
- Quickstart: cp .env.example .env && docker compose up -d postgres.
- Quickstart: - A model API key (see Models)

## Limitations and caveats

- License and security: This project is licensed under the Apache License 2.0. Third-party
- License and security: dependency licenses are listed in
- License and security: THIRD_PARTY_NOTICES.md.
- License and security: Third-party content included in this repository is MIT licensed and documented
- License and security: in THIRD_PARTY_NOTICES.md:
- License and security: - datasets/wideworldimporters/: a Postgres
- License and security: port of Microsoft's WideWorldImporters sample database
- License and security: (microsoft/sql-server-samples,

## Evidence and provenance

- README: https://github.com/NVIDIA/auto-ontology-eval/blob/main/README.md
- README SHA: 556a1e6415bd5622addf859b41532f551640eaf0
- Manifests: pyproject.toml, docker/auto_ontology_agent/Dockerfile, resources_servers/auto_ontology_sql/requirements.txt, resources_servers/schema_only_sql/requirements.txt, responses_api_agents/auto_ontology_agent/requirements.txt
- Sampled source files: auto_ontology_eval/bird_interact/server.py, main.py, resources_servers/auto_ontology_sql/app.py, resources_servers/schema_only_sql/app.py
- Git tree state: captured
- Evidence fingerprint: e0e726ac5ea04ed0616c7aeddff66d71ab3bdb74abbd832d091bad43308fb87d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
