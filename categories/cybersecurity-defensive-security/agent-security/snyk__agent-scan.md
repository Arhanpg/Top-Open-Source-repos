---
repository: snyk/agent-scan
url: https://github.com/snyk/agent-scan
category: cybersecurity-defensive-security
subcategory: agent-security
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P3 / T1 / E2 / Actively developed.
---

# snyk/agent-scan

**GitHub:** [https://github.com/snyk/agent-scan](https://github.com/snyk/agent-scan)  
**Category:** cybersecurity-defensive-security / agent-security  
**Source-report category:** 15. Cybersecurity and Defensive Security  
**Stars in report (2026-12-02):** 3,300  
**License in report:** Apache-2.0  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Auto-discovers installed AI coding harnesses, MCP server configurations, and SKILL.md agent skills on developer machines or CI, scanning them for hidden prompt injections, tool poisoning, tool shadowing, rug-pull definition drift, malicious scripts, and hardcoded secrets.

## Why it is useful

Addresses a fast-growing 2026 attack vector—poisoned community MCP servers and agent skills capable of exfiltrating credentials or hijacking Claude Code/Cursor/Copilot sessions.

## Core features

Auto-discovery across Claude Code/Desktop, Cursor, VS Code, Windsurf, Gemini CLI, GitHub Copilot, Amp, and Amazon Q across System/User/Project/Plugin scopes; 14–15 distinct risk detectors (v0.6+ risk-scored API); interactive y/n consent gate before launching stdio MCP servers; SSRF protection blocking cloud metadata IPs (169.254.0.0/16, fd00:ec2::254); --storage-file state pinning to catch rug-pull changes; standalone signed binaries + SBOMs.

## Technology stack

Python (pyproject.toml, uvx snyk-agent-scan), Homebrew formula direct deps verified (certifi, cryptography 50.0.2, libyaml, pydantic 2.14.3, python@3.15, rpds-py), standalone OS binaries.

## Architecture

Local CLI discovers configs → executes/inspects stdio MCP metadata (redacting secrets in v0.6+) → submits signatures/skills to Snyk's 2026-07-10 cloud analysis API → returns risk verdicts/CI exit codes.

## Installation and quick start

Set export SNYK_TOKEN=..., then run uvx snyk-agent- scan@latest or brew install snyk-agent-scan; local inspection without cloud upload via snyk-agent-scan inspect.

## Practical use cases and integration

Auditing developer workstations before installing community MCP/skills, CI gating on .mcp.json changes, and enterprise fleet MDM scanning via Snyk Evo.

## Community and trend evidence

Rebranded after Snyk's June 2025 acquisition of Invariant Labs; reached 3.3k stars; recommended in nowucca.com Nov 2026 agent- security audit in place of ambiguous AgentGuard repos.

## License and security

Apache-2.0 CLI code; important privacy/runtime caveat: requires a Snyk account + SNYK_TOKEN and transmits client configs, MCP tool signatures, and skill files to Snyk's cloud API (secrets redacted in v0.6+); launching untrusted stdio servers carries local execution risk.

## Limitations and risks

Cloud API dependency with free-tier daily quota (no fully offline analyzer; consider mcp-guard if offline required); third-party docs note stdio-only MCP focus (HTTP/SSE limitations) and residual DNS-rebinding window; experimental CLI JSON schema may break between releases; no npm package.

## Engineering value score

8.81 / 10 (Usefulness: 8.8 | Popularity: P3 (C:8.0) | Trend: T1 (A:9.5) — U:8.8 P:8.8 I:9.2 Q:8.6 D:8.8 C:8.0 A:9.5 N:9.4 G:8.8 R:8.4).

## Evidence and audit status

Directly browsed GitHub repo, docs/scanning.md, Homebrew formula deps, and independent AugmentCode review (github.com/snyk/agent- scan, formulae.brew.sh). README, Homebrew direct deps, and cloud-API limitations verified; runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
