# NVIDIA/auto-ontology

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/auto-ontology
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T09:28:29+00:00

## Project purpose

SPDX-FileCopyrightText: Copyright (c) 2026, NVIDIA CORPORATION & AFFILIATES. All rights reserved. SPDX-License-Identifier: Apache-2.0 -->

## Why this project is used

Auto Ontology is a Python framework for building semantic, graph-based reasoning layers over data. It enables deterministic query generation, better context retrieval, and more explainable AI for LLM and agent workflows.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, TypeScript, PLpgSQL, CSS, Standard ML, Dockerfile, Shell, Go Template, Makefile, JavaScript, Mako
- Frameworks/libraries: Unknown / not established
- Dependency names: @better-auth/api-key, @better-auth/core, @better-auth/mcp, @better-auth/oauth-provider, @better-auth/sso, @nvidia/foundations-react-core, @prisma/adapter-pg, @prisma/client, @sigma/node-border, @svgr/webpack, @tailwindcss/postcss, @tanstack/react-query, @types/d3-force, @types/node, @types/pg, @types/react, @types/react-dom, alembic, apache-ossie-nvidia-auto-ontology, axios, better-auth, cryptography, d3-force, databricks-sql-connector, dayjs, dotenv, duckdb, eslint, eslint-config-next, fastapi, google-cloud-bigquery, graphology, httpx, hvac, importlib-metadata, langchain-core, langchain-nvidia-ai-endpoints, langchain-openai, langchain-postgres, mysql-connector-python, next, numpy, openai, oracledb, pandas, pg, prettier, prisma, psycopg, psycopg-pool, pure-sasl, pydantic, pyheavydb, pyhive, pyjks, python-dotenv, python-multipart, pyyaml, react, react-dom, regex, requests, sigma, snowflake-connector-python, sqlalchemy, sqlglot, tailwindcss, thrift, thrift-sasl, tqdm, trino, ts-morph, tsx, typescript, uvicorn, vite, vitest, zod
- Build/package tools: Docker build configuration, npm-compatible manifest, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: auto_ontology/server/__main__.py, auto_ontology/conversations/sources/app.py, auto_ontology/ingestion_service/__main__.py, auto_ontology/retrieval/text_to_sql/main.py

## Setup and usage

- Quickstart: This runs Auto Ontology with Docker Compose against Wide World Importers,
- Quickstart: Microsoft's sample sales database. You need Docker with Compose v2,
- Quickstart: uv, and an NVIDIA API key (nvapi-...) from
- Quickstart: 1. Clone the repository and create .env:
- Quickstart: git clone https://github.com/NVIDIA/auto-ontology.git && cd auto-ontology
- Quickstart: Then set these values in .env:
- Quickstart: DEFAULT_MODELS_API_KEY=nvapi-...
- Quickstart: APP_URL=http://localhost:3000

## Limitations and caveats

- Security: Report security vulnerabilities as described in SECURITY.md.

## Evidence and provenance

- README: https://github.com/NVIDIA/auto-ontology/blob/main/README.md
- README SHA: c1ecac1fe856762b9eb1073d1b98e20d32c2795a
- Manifests: Dockerfile, Makefile, pyproject.toml, frontend/Dockerfile, frontend/package.json, mcp/Dockerfile
- Sampled source files: auto_ontology/server/__main__.py, auto_ontology/conversations/sources/app.py, auto_ontology/ingestion_service/__main__.py, auto_ontology/retrieval/text_to_sql/main.py
- Git tree state: captured
- Evidence fingerprint: fb50e929211a7259902bb1bec2fa8d4a2d0e22ba9365cb5e301223ecd9b2cdac

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
