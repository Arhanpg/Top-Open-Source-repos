# SAP/leanix-self-built-software-agent

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/leanix-self-built-software-agent
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:16:45+00:00

## Project purpose

A CLI tool and library for automated discovery and analysis of self-built software in GitHub repositories using AI agents. Identifies services, dependencies, technology stacks, and runtime details without human intervention.

## Why this project is used

This is an automated software discovery system that uses AI agents to analyze GitHub repositories and identify self-built software running in production environments. Core Purpose The project aims to discover and catalog self-built software without human intervention by: Automatically analyzing GitHub repositories in an organization Classifying ...

## Core features

- Generates comprehensive software catalogs from GitHub organizations and repositories: Generates comprehensive software catalogs from GitHub organizations and repositories
  - Evidence: README.md#Features
- Supports multiple LLM providers: OpenAI, Azure OpenAI, Anthropic Claude, and SAP AI Core: Supports multiple LLM providers: OpenAI, Azure OpenAI, Anthropic Claude, and SAP AI Core
  - Evidence: README.md#Features
- Automatic repository classification and service discovery: Automatic repository classification and service discovery
  - Evidence: README.md#Features
- Works seamlessly with PostgreSQL or SQLite databases: Works seamlessly with PostgreSQL or SQLite databases
  - Evidence: README.md#Features
- Built on LangGraph for sophisticated multi-agent workflows: Built on LangGraph for sophisticated multi-agent workflows
  - Evidence: README.md#Features
- Production-ready with structured logging and error handling: Production-ready with structured logging and error handling
  - Evidence: README.md#Features

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: asyncpg, click, databases, dotenv, init-llm, langchain, langchain-anthropic, langchain-community, langchain-openai, langgraph, mypy, psycopg2-binary, pygithub, requests, rich, ruff, sap-ai-sdk-gen, sqlalchemy, structlog
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/cli/main.py, src/__init__.py, src/ai_provider/__init__.py, src/ai_provider/ai_provider.py

## Setup and usage

- Quick Start: Create an organization context file:
- Quick Start: mkdir -p ~/.sbs-discovery
- Quick Start: cat > ~/.sbs-discovery/myorg.md << 'EOF'
- SQLite (Quick Start): SQLite is used by default with no additional configuration:
- SQLite (Quick Start): export DATABASE_URL="sqlite:///./ai_discovery.db"

## Limitations and caveats

- Security / Disclosure: If you find any bug that may be a security problem, please follow our instructions at in our security policy on how to report it. Please do not create GitHub issues for security-related doubts or problems.

## Evidence and provenance

- README: https://github.com/SAP/leanix-self-built-software-agent/blob/main/README.md
- README SHA: f19d94afdd0071cf9244460545874faa1ab4e732
- Manifests: pyproject.toml
- Sampled source files: src/cli/main.py, src/ai_provider/ai_provider.py
- Git tree state: captured
- Evidence fingerprint: c9e25473a5163ea501381229ea324da11178e2053cd4ce0e611a4f05639a2ba6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
