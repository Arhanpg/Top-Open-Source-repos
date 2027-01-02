# google/cybernetic-agent-governance-engine

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/cybernetic-agent-governance-engine
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:26:41+00:00

## Project purpose

A runtime control plane that sits between an AI agent and the things it can actually do. Every tool call, spend, and actuation passes through a deterministic policy pipeline that either clears it or refuses it — and writes a signed, tamper-evident receipt either way.

## Why this project is used

A runtime control plane that sits between an AI agent and the things it can actually do. Every tool call, spend, and actuation passes through a deterministic policy pipeline that either clears it or refuses it — and writes a signed, tamper-evident receipt either way.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, HCL, Shell, TLA, Dockerfile, Open Policy Agent, Makefile, TypeScript, Opa
- Frameworks/libraries: Unknown / not established
- Dependency names: aiohttp, cachetools, cage-jurisdiction-apac-mas, cage-jurisdiction-eu-ecb, cage-jurisdiction-spi, cage-jurisdiction-us-fed, cryptography, fastapi, httptools, httpx, mcp, nest-asyncio, networkx, opentelemetry-api, opentelemetry-exporter-otlp, opentelemetry-sdk, opentelemetry-semantic-conventions-ai, prometheus-client, pydantic, python-dotenv, python-json-logger, redis, sse-starlette, uvicorn, uvloop
- Build/package tools: Docker build configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: packages/cage-conformance/src/cage_conformance/cli.py, src/eval_harness/cli.py, src/governed_financial_advisor/server.py, src/integrations/inference_stub/server.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Security and compliance status: > CAGE holds no Authorization to Operate and has had no independent security assessment. It is a reference architecture. Anyone deploying it in a regulated environment must do their own risk assessment.

## Evidence and provenance

- README: https://github.com/google/cybernetic-agent-governance-engine/blob/main/README.md
- README SHA: b0f56578e97cd9d9b7e58cbfbea142fe5c56832a
- Manifests: Dockerfile, Makefile, pyproject.toml, contrib/openshell-provider-cage/pyproject.toml, mcp-servers/infrastructure/pyproject.toml, packages/cage-client/pyproject.toml
- Sampled source files: packages/cage-conformance/src/cage_conformance/cli.py, src/eval_harness/cli.py, src/governed_financial_advisor/server.py, src/integrations/inference_stub/server.py
- Git tree state: captured
- Evidence fingerprint: ee414e63705e35e2787f96dc9887cbe81c3a2e532d94e2bd5fbd630253c00364

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
