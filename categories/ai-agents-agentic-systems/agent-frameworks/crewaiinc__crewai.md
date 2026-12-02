---
repository: crewAIInc/crewAI
url: https://github.com/crewAIInc/crewAI
category: ai-agents-agentic-systems
subcategory: agent-frameworks
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P1 / T2 / E2 / Production- oriented.
---

# crewAIInc/crewAI

**GitHub:** [https://github.com/crewAIInc/crewAI](https://github.com/crewAIInc/crewAI)  
**Category:** ai-agents-agentic-systems / agent-frameworks  
**Source-report category:** 3. AI Agents and Agentic Systems  
**Stars in report (2026-12-02):** 61,400  
**License in report:** MIT  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Standalone Python framework (independent of LangChain) combining role-playing autonomous agent teams (Crews) with deterministic state-managed Flows for structured multi-step automation.

## Why it is useful

Low entry barrier for mapping human team workflows into agent systems, enhanced in 2026 with streaming tool-call events, JSONC-first scaffolding, and official AI coding-agent Skills.

## Core features

Dual Crews + Flows architecture; human-in-the-loop review gates; structured Pydantic/JSON outputs; local model compatibility (Ollama, LM Studio); uv- managed project scaffolding (agents/*.jsonc, crew.jsonc, or classic YAML); CrewAI Skills for Claude Code/Cursor/Codex.

## Technology stack

Python >=3.10,<3.14, uv package management, Pydantic, optional MCP docs server; commercial CrewAI AMP Suite control plane.

## Architecture

Lightweight Python core balancing autonomous agent delegation (Crews) inside explicit conditional Python business-logic graphs (Flows).

## Installation and quick start

uv tool install crewai && crewai create crew my_project && crewai run.

## Practical use cases and integration

Marketing/research pipelines, customer-service automation, and rapid multi-agent prototyping with local Ollama or Docling ingestion.

## Community and trend evidence

61.4k stars, ~2.5M monthly PyPI downloads, 100,000+ certified developers reported by vendor (learn.crewai.com).

## License and security

MIT core; collects anonymous framework telemetry (opt-outable; vendor states prompts/API responses are not collected by default); enterprise tracing/RBAC/SSO live in paid AMP Suite.

## Limitations and risks

Independent reviews flag opaque prompt flows, limited built-in observability without AMP, and rigid high-level abstractions under complex production debugging.

## Engineering value score

8.33 / 10 (Usefulness: 8.3 | Popularity: P1 (C:9.2) | Trend: T2 (A:9.0) — U:8.3 P:8.8 I:7.8 Q:7.8 D:8.5 C:9.2 A:9.0 N:7.5 G:8.5 R:8.0).

## Evidence and audit status

Directly browsed GitHub repo (github.com/crewAIInc/crewAI) and Dec 2, 2026 Firecrawl review. README and CLI verified; raw manifest and runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
