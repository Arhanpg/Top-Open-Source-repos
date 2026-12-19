# SAP/langgraph-checkpoint-sap-agent-memory-service

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/langgraph-checkpoint-sap-agent-memory-service
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T00:13:33+00:00

## Project purpose

This library provides an implementation of LangGraph's checkpoint saver backed by the SAP HANA Agent Memory Service. Use it when you want LangGraph state persistence backed by SAP Agent Memory Service for durable, long-running workflows and agents.

## Why this project is used

A free, open-source LangGraph's checkpoint saver that uses SAP Agent Memory Service. It enables state persistence backed by SAP Agent Memory Service for durable, long-running workflows and agents.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: httpx, langgraph-checkpoint, urllib3, uuid6
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: langgraph/checkpoint/sap/agent_memory/__init__.py, langgraph/checkpoint/sap/agent_memory/_http.py, langgraph/checkpoint/sap/agent_memory/checkpointer.py

## Setup and usage

- Installation: pip install langgraph-checkpoint-sap-agent-memory-service # Using pip
- Installation: uv add langgraph-checkpoint-sap-agent-memory-service # Using uv
- Quick start: Declare the auth flow explicitly with auth= — choose **XSUAA** or **IAS** depending on how your service instance is configured:

## Limitations and caveats

- Security / Disclosure: If you find any bug that may be a security problem, please follow our instructions at in our security policy on how to report it. Please do not create GitHub issues for security-related doubts or problems.

## Evidence and provenance

- README: https://github.com/SAP/langgraph-checkpoint-sap-agent-memory-service/blob/main/README.md
- README SHA: 6d59aca62cd627d980dc7f33267650c3c65cf597
- Manifests: Makefile, pyproject.toml
- Sampled source files: langgraph/checkpoint/sap/agent_memory/__init__.py, langgraph/checkpoint/sap/agent_memory/_http.py, langgraph/checkpoint/sap/agent_memory/checkpointer.py
- Git tree state: captured
- Evidence fingerprint: 72eff1b497578d6a2ac71010afce41d15dcff4182071033cf49bc494a26e75b3

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
