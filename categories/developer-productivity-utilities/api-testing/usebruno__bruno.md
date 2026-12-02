---
repository: usebruno/bruno
url: https://github.com/usebruno/bruno
category: developer-productivity-utilities
subcategory: api-testing
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P2 / T1 / E1 / Production-oriented.
---

# usebruno/bruno

**GitHub:** [https://github.com/usebruno/bruno](https://github.com/usebruno/bruno)  
**Category:** developer-productivity-utilities / api-testing  
**Source-report category:** 16. Developer Productivity and Engineering Utilities  
**Stars in report (2026-12-02):** 48,700  
**License in report:** MIT  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Offline-only, Git-native desktop IDE and CLI for exploring, scripting, and CI-testing REST, GraphQL, gRPC, and WebSocket APIs using plain-text OpenCollection YAML files stored directly inside your repository—replacing cloud-forced Postman and Insomnia.

## Why it is useful

Keeps credentials and collections 100% local on developer disks, enables standard pull-request diffs on API tests, and ships an official multi-arch Docker image + GitHub Action for automated CI gating.

## Core features

Plain-text OpenCollection YAML filesystem storage; REST, GraphQL, gRPC, WebSocket support; JS pre-request/post-response test assertions; bruno-mock server package (Nov 2026); official @usebruno/cli (bru run, --reporter-junit/html/json); non-root ~133 MB Alpine Docker image (usebruno/cli); usebruno/bruno-cli-action@v1 auto-injecting JUnit counts; 21 README languages (including Hindi and Bengali).

## Technology stack

TypeScript/JavaScript, Node.js (24.22.3 / 22.23.5 security bumps Nov 2026), Electron desktop app, Docker (node:22-alpine), GitHub Actions.

## Architecture

Local filesystem repository (opencollection.yml, request YAML files, environments/) shared identically by desktop IDE, VS Code extension, CLI, and containerized CI runners.

## Installation and quick start

brew install bruno, winget install Bruno.Bruno, flatpak install com.usebruno.Bruno, or npm install -g @usebruno/cli; run tests via bru run --env staging.

## Practical use cases and integration

Co-locating API integration test suites alongside Spring Boot/FastAPI/Hono codebases and gating GitHub PRs via usebruno/bruno-cli- action@v1.

## Community and trend evidence

48.7k stars (50k+ noted on product site); India FOSS 3.0 conference talk; GA launch of official Docker image & GitHub Action.

## License and security

MIT License (trademark held by Anoop M D); explicitly offline-only with zero cloud-sync telemetry; paid commercial tiers exist for extra team features while majority remain MIT open source.

## Limitations and risks

Intentionally zero cloud sync (requires Git for team collaboration); high open-issue volume (1,400) reflects rapid user growth; older CLI -o/-f flags deprecated in favor of --reporter-*.

## Engineering value score

9.24 / 10 (Usefulness: 9.5 | Popularity: P2 (C:9.5) | Trend: T1 (A:9.8) — U:9.5 P:9.7 I:8.6 Q:9.0 D:9.2 C:9.5 A:9.8 N:8.8 G:9.4 R:8.0).

## Evidence and audit status

Directly browsed GitHub repo, CI/CD docs, and official blog (github.com/usebruno/bruno, docs.usebruno.com). README, Node security versions, CLI/Docker specs, and commercial boundary verified; raw package.json and runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
