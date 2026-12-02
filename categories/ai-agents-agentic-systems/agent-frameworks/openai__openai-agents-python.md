---
repository: openai/openai-agents-python
url: https://github.com/openai/openai-agents-python
category: ai-agents-agentic-systems
subcategory: agent-frameworks
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P2 / T1 / E2 / Actively developed.
---

# openai/openai-agents-python

**GitHub:** [https://github.com/openai/openai-agents-python](https://github.com/openai/openai-agents-python)  
**Category:** ai-agents-agentic-systems / agent-frameworks  
**Source-report category:** 3. AI Agents and Agentic Systems  
**Stars in report (2026-12-02):** 30,900  
**License in report:** Catalogued MIT (raw LICENSE blob not captured in retrieved overview—verify in Batch 2)  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Lightweight Python framework for multi-agent workflows, tool handoffs, containerized sandbox execution, and real-time voice pipelines without heavyweight graph boilerplate.

## Why it is useful

Second-highest Python adoption (~19.6M monthly downloads) with clean primitives spanning text, sandbox, realtime WebSocket (gpt-realtime-2.1), and STT→Agent→TTS voice agents.

## Core features

Four execution modes (Text, Sandbox via UnixLocalSandboxClient/DockerSandboxClient, Realtime WebSocket, VoicePipeline); provider-agnostic support across 100+ LLMs via LiteLLM/any-llm; input/output guardrails; MCP tools; automatic session persistence (including Redis extra); built-in run tracing.

## Technology stack

Python 3.10+, Pydantic, Requests, MCP Python SDK, Griffe; optional websockets, SQLAlchemy, Redis, Docker, LiteLLM; dev toolchain uses uv, ruff, mypy, Pyright, pytest.

## Architecture

Minimalist Agent + Runner core using explicit handoffs and agents-as-tools rather than heavy DAG wrappers.

## Installation and quick start

uv add openai-agents or pip install openai-agents (extras: [voice], [redis], [docker]); set OPENAI_API_KEY and call Runner.run_sync().

## Practical use cases and integration

Customer-support voice bots, containerized long- horizon coding/analysis agents, and provider-swappable Python services.

## Community and trend evidence

#2 in monthly PyPI downloads (~19.6M) in Firecrawl's Dec 2, 2026 review.

## License and security

Open-source Python SDK (confirm raw LICENSE file in Batch 2); contribution caveat: pull requests are restricted to repository collaborators only (external PRs are not accepted).

## Limitations and risks

Tight coupling to OpenAI hosted tools (file/web search, computer use) risks vendor lock-in; collaborator-only PR policy restricts external community patches.

## Engineering value score

8.73 / 10 (Usefulness: 8.8 | Popularity: P2 (C:9.0) | Trend: T1 (A:9.2) — U:8.8 P:9.0 I:8.2 Q:8.8 D:9.0 C:9.0 A:9.2 N:7.5 G:9.0 R:8.0).

## Evidence and audit status

Directly browsed GitHub repo (github.com/openai/openai-agents-python) and comparative review. README and optional dependencies verified; raw manifest, LICENSE blob, and runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
