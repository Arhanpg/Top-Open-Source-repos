---
repository: reflex-dev/reflex
url: https://github.com/reflex-dev/reflex
category: web-development
subcategory: python-web-frameworks
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P2 / T2 / E2 / Production-oriented.
---

# reflex-dev/reflex

**GitHub:** [https://github.com/reflex-dev/reflex](https://github.com/reflex-dev/reflex)  
**Category:** web-development / python-web-frameworks  
**Source-report category:** 7. Web Development  
**Stars in report (2026-12-02):** 29,100  
**License in report:** Apache-2.0  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Enables Python engineers to build reactive full-stack web apps—UI components, typed state classes, async event handlers, and backend routes—entirely in Python without maintaining a split JavaScript/React codebase.

## Why it is useful

Bridges the gap between lightweight Streamlit prototypes and full React/FastAPI monorepos while integrating natively with Python ML/data packages, Postgres, Databricks, and MCP agent toolkits.

## Core features

Pure-Python rx.State + @rx.event reactive model; hot reload; decoupled reflex-frontend JS package; HTTPX2 migration (#7970); Ed25519 trigger-signature verification (reflex_build_sdk.triggers); companion reflex-dev/agent-skills MCP plugin and reflex-dev/xy Python charting library (1.9k★); air-gapped/on-prem/cloud deployment.

## Technology stack

Python (>=3.11 floor prepared for v0.10), uv (pyproject.toml, uv.lock), Pyright typing, compiled JS frontend (reflex-frontend), React component wrapping (component-template), Docker.

## Architecture

Compiles Python component trees into a React/JS frontend communicating over event streams with a Python backend state engine; supports custom event-based rx.Middleware for session protection.

## Installation and quick start

uv init && uv add reflex && uv run reflex init && uv run reflex run (serves on http://localhost:3000).

## Practical use cases and integration

AI/ML dashboards, LlamaIndex/Weaviate RAG portals, internal enterprise tools, and Python-first SaaS MVPs.

## Community and trend evidence

Listed as leading open-source alternative to GitHub Spark on openalternative.co (which notes Fortune 500 production usage); 29.1k stars; active Nov 2026 commits.

## License and security

Apache-2.0 framework (commercial managed cloud + SOC 2/HIPAA enterprise tier offered separately); Ed25519 webhook delivery verification added late 2026.

## Limitations and risks

Event-based auth middleware (rx.Middleware) is under- documented in core docs (requiring manual state-protection patterns); architecture blog URL and .python-version file unavailable during browse.

## Engineering value score

8.76 / 10 (Usefulness: 8.7 | Popularity: P2 (C:8.8) | Trend: T2 (A:9.5) — U:8.7 P:9.0 I:8.5 Q:8.6 D:9.0 C:8.8 A:9.5 N:8.5 G:8.6 R:8.2).

## Evidence and audit status

Directly browsed GitHub repo, org repos, releases, and discussions (github.com/reflex-dev/reflex, openalternative.co). README, repo layout, and commits verified; raw pyproject.toml and runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
