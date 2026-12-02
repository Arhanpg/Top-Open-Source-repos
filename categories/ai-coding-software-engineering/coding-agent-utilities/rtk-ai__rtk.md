---
repository: rtk-ai/rtk
url: https://github.com/rtk-ai/rtk
category: ai-coding-software-engineering
subcategory: coding-agent-utilities
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P1 / T1 / E1 / Actively developed.
---

# rtk-ai/rtk

**GitHub:** [https://github.com/rtk-ai/rtk](https://github.com/rtk-ai/rtk)  
**Category:** ai-coding-software-engineering / coding-agent-utilities  
**Source-report category:** 6. AI Coding and Software Engineering Tools  
**Stars in report (2026-12-02):** 88,500  
**License in report:** Dual — Apache-2.0 (rtk / rtk-oss) + BUSL-1.1 (rtk-engine, rtk-proxy)  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Single zero-dependency Rust binary that hooks into 18 AI coding agents (PreToolUse) to transparently compress verbose shell outputs (git, cargo, npm, pytest, docker, kubectl) by 60–90% in under 25 ms (author figures) before output bytes enter the LLM context window.

## Why it is useful

Cuts context bloat across agentic coding sessions without changing developer commands, while preserving exit codes and prompt-cache stability.

## Core features

100+ command filters (safety guarantees: never blocks, never expands output, always exposes raw recall / rtk bypass); rtk gain / rtk discover / rtk session savings analytics; composable pipeline.toml rules; optional rtk-proxy API traffic daemon; dual V1/V2 OpenCode/Claude/Cursor/Codex/Gemini plugins.

## Technology stack

Rust single binary (src/, engine/, proxy/), TypeScript/Shell agent hooks (hooks/opencode/rtk.ts, hooks/pi/rtk.ts), Homebrew/winget installers.

## Architecture

Agent hook intercepts bash command → rtk rewrite maps command via src/discover/registry.rs → filters stdout before returning compact summary to agent; optional separate rtk-proxy archive handles API-level compression.

## Installation and quick start

brew install rtk (or pure Apache-2.0 brew install rtk-ai/tap/rtk- oss; Windows winget install rtk-ai.rtk), then rtk init -g.

## Practical use cases and integration

Practical add-on for Claude Code, OpenCode, Cursor, Copilot, Codex, and Gemini CLI users handling verbose test/build logs.

## Community and trend evidence

88.5k stars, 785 open/recent PRs, active compatibility engineering with OpenCode 2.x and MiMo-Code.

## License and security

Verify edition carefully: default binary bundles BUSL-1.1 rtk- engine (free for internal production, prohibits commercial SaaS resale); organizations requiring strict OSI licensing must install RTK_EDITION=oss (rtk-oss). Telemetry is off by default; zero command/file content transmitted.

## Limitations and risks

60–90% bash output reduction does not equal 60–90% total API bill reduction (prompt/history/output tokens dilute total savings; best community pipeline cited in README cut total cost ~20.2%); token counts are bytes / 4 estimates; plugin edge cases noted on OpenCode Desktop Electron & Windows (addressed across v0.52– v1.2.0).

## Engineering value score

9.23 / 10 (Usefulness: 9.2 | Popularity: P1 (C:9.5) | Trend: T1 (A:9.8) — U:9.2 P:9.4 I:9.2 Q:9.0 D:9.0 C:9.5 A:9.8 N:9.4 G:9.2 R:8.2).

## Evidence and audit status

Directly browsed GitHub repo, docs/guide/index.md, and OpenCode hook issue/source threads (github.com/rtk-ai/rtk). README, issue- embedded hook TS source, and BUSL/Apache boundary verified; runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
