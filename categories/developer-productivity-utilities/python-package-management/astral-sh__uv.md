---
repository: astral-sh/uv
url: https://github.com/astral-sh/uv
category: developer-productivity-utilities
subcategory: python-package-management
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P1 / T1 / E1 / Production-oriented.
---

# astral-sh/uv

**GitHub:** [https://github.com/astral-sh/uv](https://github.com/astral-sh/uv)  
**Category:** developer-productivity-utilities / python-package-management  
**Source-report category:** 16. Developer Productivity and Engineering Utilities  
**Stars in report (2026-12-02):** 92,900  
**License in report:** Dual Apache-2.0 OR MIT  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Single zero-dependency Rust binary replacing pip, pip- tools, pipx, poetry, pyenv, twine, and virtualenv at 10–100× faster speeds (project claim) with universal cross-platform lockfiles (uv.lock), PEP 735 dependency groups, and PEP 723 single-file script isolation.

## Why it is useful

Highest-scoring repository in Batch 1 (9.74 / 10)—widely adopted across modern 2026 Python AI and data repositories inspected in Batch 1 (including vllm, crewAI, reflex, marimo, qdrant tests, snyk-agent-scan, and lerobot).

## Core features

PubGrub CDCL SAT resolver with forked-and-merged universal platform marker normalization; HTTP range requests reading wheel metadata without downloading 100 MB+ PyTorch archives; 64-bit integer-packed version comparisons; global content- addressed deduplication cache; Cargo-style workspaces; uvx ephemeral tool execution; built-in Python toolchain installer (uv python install 3.12); uv self update.

## Technology stack

Pure Rust (crates/, Cargo.toml, dist-workspace.toml), zero runtime dependencies (deps.dev PyPI verified: 0 dependencies, 394 direct / 898 indirect package dependents as of Nov 4, 2026), Docker (ghcr.io/astral-sh/uv).

## Architecture

Modular Rust Cargo workspace implementing a formal CDCL SAT solver, algebraic decision-diagram marker normalizer, ZIP central-directory range fetcher, and wheel installer.

## Installation and quick start

curl -LsSf https://astral.sh/uv/install.sh | sh (macOS/Linux), irm https://astral.sh/uv/install.ps1 | iex (Windows), brew install uv, or pipx install uv; manage projects via uv init, uv add, uv sync, uv run.

## Practical use cases and integration

Universal foundation for Python ML, FastAPI, data science, and CI/CD pipelines—accelerating Docker and GitHub Actions environment builds.

## Community and trend evidence

Reached 23.3% usage in the opt-in 2026 Stack Overflow Developer Survey (10,889 package-manager respondents) with top-tier admired scores; 92.9k stars.

## License and security

Dual Apache-2.0 OR MIT (maximum commercial freedom); lockfiles support --frozen reproducible CI builds.

## Limitations and risks

Source-only sdist packages still require executing setup.py to discover metadata; raw crates/ directory contents not expanded during web browse.

## Engineering value score

9.74 / 10 (Usefulness: 9.9 | Popularity: P1 (C:9.9) | Trend: T1 (A:10.0) — U:9.9 P:9.9 I:9.5 Q:9.7 D:9.7 C:9.9 A:10.0 N:9.2 G:9.8 R:9.2).

## Evidence and audit status

Directly browsed GitHub repo, official docs, deps.dev PyPI metadata, and pydevtools internals (github.com/astral-sh/uv, docs.astral.sh/uv, deps.dev). README, zero-dep registry status, and resolver architecture verified; runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
