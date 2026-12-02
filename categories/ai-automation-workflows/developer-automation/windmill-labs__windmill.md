---
repository: windmill-labs/windmill
url: https://github.com/windmill-labs/windmill
category: ai-automation-workflows
subcategory: developer-automation
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P2 / T1 / E1 / Production-oriented.
---

# windmill-labs/windmill

**GitHub:** [https://github.com/windmill-labs/windmill](https://github.com/windmill-labs/windmill)  
**Category:** ai-automation-workflows / developer-automation  
**Source-report category:** 5. AI Automation and Workflow Systems  
**Stars in report (2026-12-02):** 18,800  
**License in report:** AGPL-3.0 (core) + Proprietary Enterprise  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Code-first self-hostable developer platform turning scripts in 20+ languages into auto-generated UIs, webhook APIs, scheduled DAG workflows, internal dashboards, and review-gated AI sessions—unifying Retool, n8n, Airflow, and Lovable on PostgreSQL.

## Why it is useful

Delivers low job-dispatch overhead (vendor-reported ~50 ms) via a stateless Rust worker fleet and nsjail sandboxing without requiring Kafka, etcd, or Cassandra—just Postgres.

## Core features

20+ script languages (Python with uv, TS/JS with Bun, Go, Rust, Bash, SQL, GraphQL, PowerShell, Java, C#, Ansible); auto-lockfiles and auto-generated parameter UIs; visual YAML DAG builder + workflow-as-code; Svelte 5 low-code/full-code React app builder; workspace-forked AI sessions with PR approval gates; triggers via webhooks, crons, Kafka, WebSockets, emails.

## Technology stack

Rust backend/workers, Svelte 5 frontend, PostgreSQL job queue/state, nsjail + PID namespace sandboxing, Bun (default TS), Python 3 + uv, Docker Compose, Kubernetes Helm charts.

## Architecture

Stateless Rust API servers and tagged worker fleets polling PostgreSQL queues, isolating untrusted or AI-generated script executions inside nsjail sandboxes.

## Installation and quick start

Download docker-compose.yml, Caddyfile, .env from repo main and run docker compose up -d; or deploy via helm repo add windmill https://windmill-labs.github.io/windmill-helm-charts/.

## Practical use cases and integration

Internal admin panels, ETL pipelines, synthetic monitoring (cited by DevTune as a production migration from n8n), and governed AI-built business scripts.

## Community and trend evidence

Vendor/profile materials report 4,000+ organizations, 300+ enterprise customers (Zoom, Panther Labs, CFA Institute, Photoroom), and 13× Airflow throughput in vendor benchmarks (windmill-benchmarks, refreshed Oct 2026).

## License and security

AGPL-3.0 network copyleft core; removed bundled PHP in v1.851.0 to mitigate Oct 21, 2026 PHP CVEs (CVE-2026-109618/109619); SOC 2 Type II reported; Enterprise Edition gates audit logs, Git sync, Kafka/SQS triggers, and >10 SSO users behind commercial license.

## Limitations and risks

AGPL-3.0 obligations apply if modifying and serving as SaaS; Free Community Edition caps workspaces (3), users (50), and SSO (10) and omits audit logs/Git sync; Windmill's own comparison acknowledges Temporal achieves higher throughput across many Go workers.

## Engineering value score

9.15 / 10 (Usefulness: 9.3 | Popularity: P2 (C:8.6) | Trend: T1 (A:9.8) — U:9.3 P:9.4 I:9.0 Q:9.2 D:9.0 C:8.6 A:9.8 N:9.0 G:9.2 R:8.6).

## Evidence and audit status

Directly browsed GitHub repo, org repos, benchmark docs, and AWS Marketplace release notes (github.com/windmill-labs/windmill, windmill.dev). README, architecture, and licensing boundaries verified; runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
