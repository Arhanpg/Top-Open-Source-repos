---
repository: temporalio/temporal
url: https://github.com/temporalio/temporal
category: ai-automation-workflows
subcategory: workflow-orchestration
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P2 / T2 / E1 / Production-oriented.
---

# temporalio/temporal

**GitHub:** [https://github.com/temporalio/temporal](https://github.com/temporalio/temporal)  
**Category:** ai-automation-workflows / workflow-orchestration  
**Source-report category:** 5. AI Automation and Workflow Systems  
**Stars in report (2026-12-02):** 24,800  
**License in report:** MIT  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Durable execution platform (forked from Uber Cadence) that persists full workflow state across crashes, network partitions, and months- long timers so engineers express fault-tolerant distributed processes as ordinary code.

## Why it is useful

Widely adopted benchmark for mission-critical, long-running multi-step backend and AI-agent orchestration where lost state, duplicate side effects, or partial failures are unacceptable.

## Core features

Polyglot SDKs across 8 languages (Go, Java, Python, TypeScript, .NET, PHP, Ruby, Rust); automatic retries, sagas, signals, queries, child workflows, cron/schedules, Nexus cross-namespace callbacks, and Web UI (localhost:8233).

## Technology stack

Go server (service/, common/, proto/, api/, temporal/, go.mod, Alpine 3.24.3 Docker), optional Cassandra/SQL persistence backends, gRPC, OpenTelemetry.

## Architecture

Strictly separates deterministic replayable Workflows (sandboxed in TS/Python) from side-effecting Activities executed by stateless workers polling task queues managed by Frontend, History, and Matching services.

## Installation and quick start

brew install temporal && temporal server start-dev (or Docker Compose via temporalio/docker- compose); inspect via temporal workflow list or http://localhost:8233.

## Practical use cases and integration

Payment/order sagas, multi-day human-approval AI agent lifecycles, compliance pipelines, and resilient microservices across Go/Java/Python/TS stacks.

## Community and trend evidence

Cited in 22/25 tracked workflow-orchestration prompts in Nov 2026 DevTune AI visibility dataset; ~25k weekly npm downloads for @temporalio/client (Mar 2026 PkgPulse).

## License and security

MIT License; open issues show active tracking of dependency CVEs (e.g., OpenTelemetry v1.47.0 upgrade for CVE-2026-128085, TLS client CA refresh); enterprise SSO/RBAC/audit governance reside in Temporal Cloud.

## Limitations and risks

Enforces strict workflow determinism constraints (no raw Date.now(), Math.random(), or network calls in workflow code); higher operational complexity than single-Postgres tools like Windmill; requires CLA signing for contributions.

## Engineering value score

9.43 / 10 (Usefulness: 9.6 | Popularity: P2 (C:9.4) | Trend: T2 (A:9.8) — U:9.6 P:9.4 I:9.4 Q:9.4 D:9.2 C:9.4 A:9.8 N:9.2 G:9.4 R:9.4).

## Evidence and audit status

Directly browsed GitHub repo, open issues, and comparative guides (github.com/temporalio/temporal, windmill.dev, pkgpulse.com). README, Go layout, and active issues verified; raw go.mod unavailable and runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
