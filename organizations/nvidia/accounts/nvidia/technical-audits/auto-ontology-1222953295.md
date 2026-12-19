# NVIDIA/auto-ontology

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/auto-ontology
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T14:41:47+00:00

## Project purpose

SPDX-FileCopyrightText: Copyright (c) 2026, NVIDIA CORPORATION & AFFILIATES. All rights reserved. SPDX-License-Identifier: Apache-2.0 -->

## Why this project is used

Auto Ontology is a Python framework for building semantic, graph-based reasoning layers over data. It enables deterministic query generation, better context retrieval, and more explainable AI for LLM and agent workflows.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, TypeScript, PLpgSQL, CSS, Standard ML, Dockerfile, Shell, Go Template, Makefile, JavaScript, Mako
- Frameworks/libraries: Unknown / not established
- Dependency names: @better-auth/api-key, @better-auth/core, @better-auth/mcp, @better-auth/oauth-provider, @better-auth/sso, @nvidia/foundations-react-core, @prisma/adapter-pg, @prisma/client, @sigma/node-border, @svgr/webpack, @tailwindcss/postcss, @tanstack/react-query, @types/d3-force, @types/node, @types/pg, @types/react, @types/react-dom, alembic, apache-ossie-nvidia-auto-ontology, axios, better-auth, cryptography, d3-force, databricks-sql-connector, dayjs, dotenv, duckdb, eslint, eslint-config-next, fastapi, google-cloud-bigquery, graphology, httpx, hvac, importlib-metadata, jose, langchain-core, langchain-nvidia-ai-endpoints, langchain-openai, langchain-postgres, mysql-connector-python, next, numpy, openai, oracledb, pandas, pg, prettier, prisma, psycopg, psycopg-pool, pure-sasl, pydantic, pyheavydb, pyhive, pyjks, python-dotenv, python-multipart, pyyaml, react, react-dom, regex, requests, sigma, snowflake-connector-python, sqlalchemy, sqlglot, tailwindcss, thrift, thrift-sasl, tqdm, trino, ts-morph, tsx, typescript, uvicorn, vite, vitest, zod
- Build/package tools: Docker build configuration, npm-compatible manifest, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: auto_ontology/server/__main__.py, auto_ontology/conversations/sources/app.py, auto_ontology/ingestion_service/__main__.py, auto_ontology/retrieval/entity_coverage/main.py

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
- README SHA: 6e0a1e5c9eeda9d3bfd4f23739d15810f0b42135
- Manifests: Dockerfile, Makefile, pyproject.toml, frontend/Dockerfile, frontend/package.json, mcp/Dockerfile
- Sampled source files: auto_ontology/server/__main__.py, auto_ontology/conversations/sources/app.py, auto_ontology/ingestion_service/__main__.py, auto_ontology/retrieval/entity_coverage/main.py
- Git tree state: captured
- Evidence fingerprint: 5c23eb5b39854144a3c90aa4cc306c90f3e96d8f406a9882a85829673d9bd109

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
