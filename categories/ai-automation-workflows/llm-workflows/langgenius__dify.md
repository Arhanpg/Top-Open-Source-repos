---
repository: langgenius/dify
url: https://github.com/langgenius/dify
category: ai-automation-workflows
subcategory: llm-workflows
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P1 / T1 / E1 / Production-oriented.
---

# langgenius/dify

**GitHub:** [https://github.com/langgenius/dify](https://github.com/langgenius/dify)  
**Category:** ai-automation-workflows / llm-workflows  
**Source-report category:** 5. AI Automation and Workflow Systems  
**Stars in report (2026-12-02):** 162,000  
**License in report:** Dify Open Source License (Modified Apache-2.0)  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Visual canvas and Backend-as-a-Service (BaaS) platform enabling cross-functional product and engineering teams to assemble, observe, and deploy multi-model LLM workflows, RAG pipelines, and sandboxed agents without rebuilding infrastructure.

## Why it is useful

Leads all 11 compared agent and LLM-app frameworks in total GitHub stars (162k) in Firecrawl's December 2, 2026 review, bridging visual iteration with API- exposed production endpoints.

## Core features

Interactive visual workflow canvas; hundreds of proprietary/local models (OpenAI-compatible, Ollama, Mistral, Llama); Prompt IDE with TTS; built-in PDF/PPT RAG ingestion; sandboxed autonomous agents able to execute commands, install packages, and attach MCP servers; integrated LLMOps logging with Opik, Langfuse, and Arize Phoenix; full REST BaaS API.

## Technology stack

Python (57.3%), TypeScript (40.0%), JavaScript (1.5%), Go (0.5%), CSS/HTML; Docker Compose (v2.35.0+), OpenSSL.

## Architecture

Multi-container web/API/worker/sandbox architecture exposing visual flows directly as versioned REST APIs.

## Installation and quick start

Self-host Community Edition via Docker Compose (minimum ≥2 CPU cores, ≥4 GiB RAM, Docker Compose ≥2.35.0).

## Practical use cases and integration

Rapid enterprise AI prototypes, internal RAG knowledge assistants, visual multi-model A/B evaluation, and exposing agent workflows to external apps via API.

## Community and trend evidence

Top-starred platform in Firecrawl's Dec 2, 2026 review; catalogued in awesome-ai-agent-platforms.

## License and security

Dify Open Source License (Apache-2.0 with additional commercial conditions—verify branding/multi-tenant resale clauses); SSO, RBAC, and SLAs require Dify Enterprise.

## Limitations and risks

Modified Apache license restricts white-label multi-tenant SaaS resale without commercial agreement; heavier operational footprint than pure-code Python/Rust frameworks.

## Engineering value score

9.02 / 10 (Usefulness: 9.2 | Popularity: P1 (C:10.0) | Trend: T1 (A:9.6) — U:9.2 P:9.4 I:8.4 Q:8.6 D:9.0 C:10.0 A:9.6 N:8.0 G:9.2 R:8.0).

## Evidence and audit status

Directly browsed GitHub repo (github.com/langgenius/dify) and Dec 2, 2026 review. README, language breakdown, hardware floor, and license verified; runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
