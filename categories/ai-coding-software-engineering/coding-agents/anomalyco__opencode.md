---
repository: anomalyco/opencode
url: https://github.com/anomalyco/opencode
category: ai-coding-software-engineering
subcategory: coding-agents
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P1 / T1 / E1 / Actively developed.
---

# anomalyco/opencode

**GitHub:** [https://github.com/anomalyco/opencode](https://github.com/anomalyco/opencode)  
**Category:** ai-coding-software-engineering / coding-agents  
**Source-report category:** 6. AI Coding and Software Engineering Tools  
**Stars in report (2026-12-02):** 231,000  
**License in report:** MIT  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Model-agnostic, MIT-licensed open-source AI coding agent spanning a full-screen TUI, Electron desktop app, and browser UI (opencode pair), replacing proprietary subscription-locked coding agents.

## Why it is useful

Most-starred open-source coding agent on GitHub in MorphLLM's Nov 2026 comparison (reaching 231k stars by Dec 2, ahead of openai/codex at 130k and gemini-cli at 107k), supporting 75+ providers, local Ollama/llama.cpp, and existing ChatGPT/Copilot/Claude subscriptions.

## Core features

Dual Tab-switched agents—build (full access) and plan (read-only analysis denying edits and prompting before shell execution)—plus @general background subagents; MCP server/plugin/skill ecosystem; git-backed /undo and /redo; ACP protocol (VS Code, Cursor, Zed); Terminal-Bench 2.0 score 51.7% (with Claude Opus 4.5, per Terminal Trove).

## Technology stack

TypeScript 7.0.2 (tsconfig.json), Bun (bun.lock, bunfig.toml), Turborepo monorepo (turbo.json, packages/, sdks/vscode/), Electron desktop app, Nix (flake.nix), Docker (ghcr.io/anomalyco/opencode:2.0.0).

## Architecture

Modular Turborepo monorepo separating core agent runtime, Standard Schema tool I/O, permission policies, session compaction, TUI, Electron desktop, and web pairing server.

## Installation and quick start

curl -fsSL https://opencode.ai/v2/install | bash, brew install anomalyco/tap/opencode-v2, or npm i -g @opencode/cli@latest (desktop via brew install --cask opencode-desktop).

## Practical use cases and integration

Daily repo-scale engineering with BYOK or local models, pairing with rtk-ai/rtk for token compression and HKUDS/CLI-Anything for GUI tools.

## Community and trend evidence

Grew from 181k★ (Jul 2026) → 226k★ (Nov 10) → 231k★ (Dec 2, 2026); project homepage claims 950 contributors and 16M monthly developers; broad YouTube tutorial coverage and independent reviews (NxCode, MorphLLM, Terminal Trove).

## License and security

MIT License; maintains SECURITY.md with AI-generated security report policy; important default caution: default build policy permits shell commands unless explicit permission rules are added.

## Limitations and risks

OpenCode v2 dropped v1's built-in LSP integration and GitHub Action; Windows package managers unsupported (standalone binaries required); mise <2026.10.9 installs v1; Bun/pnpm require trust/build flags; Desktop Electron lacks Bun's $ API, affecting third-party plugins.

## Engineering value score

9.33 / 10 (Usefulness: 9.5 | Popularity: P1 (C:10.0) | Trend: T1 (A:10.0) — U:9.5 P:9.6 I:9.2 Q:8.8 D:9.0 C:10.0 A:10.0 N:8.8 G: 9.5 R:8.5).

## Evidence and audit status

Directly browsed GitHub repo, opencode.ai/docs, and independent reviews (github.com/anomalyco/opencode, nxcode.io, morphllm.com). README, monorepo config files, and v2 regressions verified; raw package.json and runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
