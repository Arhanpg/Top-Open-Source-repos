---
repository: google/adk-python
url: https://github.com/google/adk-python
category: ai-agents-agentic-systems
subcategory: agent-frameworks
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P2 / T1 / E2 / Actively developed.
---

# google/adk-python

**GitHub:** [https://github.com/google/adk-python](https://github.com/google/adk-python)  
**Category:** ai-agents-agentic-systems / agent-frameworks  
**Source-report category:** 3. AI Agents and Agentic Systems  
**Stars in report (2026-12-02):** 22,400  
**License in report:** Apache-2.0  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Code-first Python framework (with companion Java, Kotlin, Go, and TypeScript editions) for composing, evaluating, and deploying deterministic and hierarchical multi-agent systems under standard software-engineering practices.

## Why it is useful

Combines compact (<100-line) ergonomic setup, built-in evaluation CLI (adk eval), human-in-the-loop tool confirmation, and one-command Docker/Cloud Run deployment, reaching ~11M monthly downloads.

## Core features

Graph-based Workflow Runtime (routing, fan-out/fan-in, loops, retries, nested workflows); Task API for multi-turn/single-turn agent delegation; MCP and OpenAPI tool support; no-code Agent Config; interactive CLI (adk run) and browser Dev UI (adk web); llms.txt/llms-full.txt context docs.

## Technology stack

Python 3.11+ (companion constraints files provided for 3.11–3.15), multi-language SDKs (Java/Kotlin/Go/TS), Docker, Google Cloud Run / Vertex AI.

## Architecture

Two core primitives—Agent (instructions, model, tools) and Workflow (graph edges)—decoupled from model providers (Gemini-optimized but model-agnostic) and deployment targets.

## Installation and quick start

pip install google-adk (recommended with constraints-3.11.txt), then adk web path/to/agents_dir or adk deploy docker --with_ui.

## Practical use cases and integration

Production multi-agent hierarchies, Cloud Run microservices, Indic voice/media workflows (paired with FastAPI + Sarvam TTS in community repositories), and regression evaluation via .evalset.json.

## Community and trend evidence

Powers Google's Agentspace internally; #3 in monthly PyPI downloads among agent frameworks in Firecrawl's Dec 2, 2026 review.

## License and security

Apache-2.0; commercial-friendly; explicit human Tool Confirmation guards high-risk tool invocations.

## Limitations and risks

Steeper onboarding when coupling with Google Cloud/Vertex AI enterprise services; GCP ecosystem gravity despite model-agnostic API.

## Engineering value score

8.79 / 10 (Usefulness: 8.8 | Popularity: P2 (C:8.8) | Trend: T1 (A:9.5) — U:8.8 P:8.8 I:8.6 Q:8.8 D:9.0 C:8.8 A:9.5 N:8.0 G:9.2 R:8.5).

## Evidence and audit status

Directly browsed GitHub repo (github.com/google/adk-python) and Dec 2, 2026 comparative review. README and CLI commands verified; raw manifest and runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
