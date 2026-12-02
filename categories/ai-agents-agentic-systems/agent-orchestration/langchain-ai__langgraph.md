---
repository: langchain-ai/langgraph
url: https://github.com/langchain-ai/langgraph
category: ai-agents-agentic-systems
subcategory: agent-orchestration
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P2 / T1 / E1 / Production-oriented.
---

# langchain-ai/langgraph

**GitHub:** [https://github.com/langchain-ai/langgraph](https://github.com/langchain-ai/langgraph)  
**Category:** ai-agents-agentic-systems / agent-orchestration  
**Source-report category:** 3. AI Agents and Agentic Systems  
**Stars in report (2026-12-02):** 45,600  
**License in report:** Catalogued MIT (raw LICENSE blob not captured in retrieved overview—verify in Batch 2)  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Low-level directed-graph orchestration engine for long- running, stateful, multi-agent workflows requiring explicit control over state transitions, failure persistence, and human approval interrupts.

## Why it is useful

Leads Python agent framework installations (~59M monthly PyPI downloads; reported in production at ~400 enterprises including Cisco, Uber, LinkedIn, BlackRock, JPMorgan, Klarna, AppFolio, and Elastic in Firecrawl's Dec 2026 review).

## Core features

Durable execution resuming automatically from failure checkpoints; suspend/resume Human-in-the-Loop state inspection and modification; short-term working plus long-term persistent cross-session memory; streaming support; Deep Agents integration; visual trajectory tracing via LangSmith.

## Technology stack

Python (with TypeScript counterpart in LangChain ecosystem), LangChain primitives, LangSmith observability.

## Architecture

Explicit stateful directed graph separating nodes, edges, checkpoint persistence, and LLM boundary calls across single-agent, hierarchical, and sequential topologies.

## Installation and quick start

Installed via PyPI (pip install langgraph); integrates with LangChain components and LangSmith Studio for visual prototyping.

## Practical use cases and integration

Regulated customer operations (Klarna case study cited in Firecrawl review), enterprise threat-detection workflows (Elastic), and Agentic RAG over Qdrant/Docling.

## Community and trend evidence

#1 in monthly PyPI downloads in Firecrawl's Dec 2, 2026 11-framework agent comparison.

## License and security

Open-source core (confirm raw LICENSE file in Batch 2) paired with optional commercial LangSmith observability/deployment platform.

## Limitations and risks

Built atop LangChain abstractions criticized by developers for indirection and customization friction at scale; steeper learning curve than CrewAI; no independent cross-framework numeric benchmarks available in Batch 1 sources.

## Engineering value score

8.89 / 10 (Usefulness: 9.0 | Popularity: P2 (C:9.5) | Trend: T1 (A:9.5) — U:9.0 P:9.2 I:8.8 Q:8.2 D:8.8 C:9.5 A:9.5 N:8.2 G:9.2 R:8.5).

## Evidence and audit status

Directly browsed GitHub README and Dec 2, 2026 comparative review (github.com/langchain-ai/langgraph, firecrawl.dev). README verified; raw manifest, LICENSE blob, and runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
