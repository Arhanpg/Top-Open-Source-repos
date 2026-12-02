---
repository: HKUDS/CLI-Anything
url: https://github.com/HKUDS/CLI-Anything
category: ai-agents-agentic-systems
subcategory: agent-tools
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P1 / T1 / E2 / Actively developed.
---

# HKUDS/CLI-Anything

**GitHub:** [https://github.com/HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)  
**Category:** ai-agents-agentic-systems / agent-tools  
**Source-report category:** 3. AI Agents and Agentic Systems  
**Stars in report (2026-12-02):** 69,800  
**License in report:** Apache-2.0  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Wraps existing GUI software (GIMP, Blender, LibreOffice, QGIS, Obsidian, Audacity, FreeCAD, Godot, Krita, OBS, Zoom, Zotero—60+ harnesses) into deterministic, testable Python CLIs so AI agents operate real applications without brittle screen-clicking.

## Why it is useful

Addresses a major practical bottleneck in desktop and computer-use agents by compiling GUI workflows into structured JSON/REPL command interfaces distributed through CLI-Hub.

## Core features

7-phase automated harness workflow (Analyze → Design → Implement Click CLI with REPL + undo/redo → Plan Tests → Validate & emit SKILL.md); cli-anything-hub registry (registry.json); meta-skills for Claude Code, Cursor, Codex, OpenCode, GitHub Copilot CLI, Pi, Hermes, and Reasonix; hardened path-traversal/XML parsing across harnesses.

## Technology stack

Python 3.10+, Click, Pytest, pip/PyPI, npm/npx, Bash/PowerShell, per-target software bindings.

## Architecture

Monorepo housing <software>/agent-harness modules alongside agent plugin adapters (.claude-plugin/, .cursor-plugin/, opencode-commands/, codex-skill/) and centralized cli-hub registries.

## Installation and quick start

pip install cli-anything-hub && cli-hub install <name>; or for coding agents npx skills add HKUDS/CLI-Anything --skill cli-hub-meta-skill -g -y, or /plugin marketplace add HKUDS/CLI-Anything in Claude Code.

## Practical use cases and integration

Agentic CAD/3D scene generation, automated document/video/diagram production, and deterministic enterprise desktop automation without vision-only GUI fragility.

## Community and trend evidence

+578 stars/day on GitHub Trending (2026-12-02), #1 spotlight in Dec 2026 YouTube Shorts developer roundups, rapid community PR merges (247 open PRs).

## License and security

Apache-2.0; actively hardening harnesses (e.g., Sketch token path- traversal fix #304, untrusted XML/SVG routing #290), though executing community CLI harnesses requires trust review.

## Limitations and risks

Requires Python 3.10+ and access to target software; Windows Claude Code users require Git for Windows (cygpath/bash) or WSL; no unified repo-wide release tag yet.

## Engineering value score

8.84 / 10 (Usefulness: 8.8 | Popularity: P1 (C:9.0) | Trend: T1 (A:9.8) — U:8.8 P:8.5 I:9.4 Q:8.2 D:8.5 C:9.0 A:9.8 N:9.5 G:9.2 R:8.8).

## Evidence and audit status

Directly browsed GitHub repo and directory tree (github.com/HKUDS/CLI-Anything). README and 60+ harness directories verified; raw manifest and runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
