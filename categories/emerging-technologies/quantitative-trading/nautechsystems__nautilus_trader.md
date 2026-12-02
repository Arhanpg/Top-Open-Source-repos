---
repository: nautechsystems/nautilus_trader
url: https://github.com/nautechsystems/nautilus_trader
category: emerging-technologies
subcategory: quantitative-trading
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P2 / T1 / E1 / Actively developed.
---

# nautechsystems/nautilus_trader

**GitHub:** [https://github.com/nautechsystems/nautilus_trader](https://github.com/nautechsystems/nautilus_trader)  
**Category:** emerging-technologies / quantitative-trading  
**Source-report category:** 20. Other Valuable and Emerging Categories  
**Stars in report (2026-12-02):** 32,000  
**License in report:** LGPL-3.0  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Production-grade, asset-class-agnostic Rust-native algorithmic trading engine with Python bindings that executes identical strategy code across nanosecond-resolution event-sourced backtests and live multi-venue execution (crypto CEX/DEX, FX, equities, futures, options, prediction/betting markets).

## Why it is useful

Minimizes backtest-to-live strategy parity drift (while transparently documenting remaining venue/latency differences) and exemplifies unusually rigorous 2026 release engineering—deterministic simulation testing (turmoil/madsim), proptest, cargo-fuzz, SLSA build provenance, and Sigstore-attested containers.

## Core features

Unified event model, nanosecond clock, Parquet data catalog, and message bus shared between backtest and live; modular venue adapters (Interactive Brokers, Databento, Binance, OKX, Bybit, Kraken, Hyperliquid, Polymarket V2, Betfair, Kalshi); advanced contingencies (OCO, OTO, OUO, icebergs, post-only); fast enough for RL/ES AI trading agents (companion nautilus_agents SDK); optional Redis state persistence.

## Technology stack

Rust 1.100.1 (mimalloc, tokio, proptest, turmoil, madsim, cargo-fuzz), Python 3.13–3.15 via PyO3, optional Redis, Docker (ghcr.io/nautechsystems/*), Makefile.

## Architecture

Deterministic single-core Rust runtime (Cache, Portfolio, Risk Engine, Execution Engine, MessageBus) interfaced with async Tokio venue adapters and Python strategy controllers via PyO3.

## Installation and quick start

pip install -U --pre nautilus_trader (for v2.0 RC line on Python 3.13–3.15) or docker run -p 8888:8888 ghcr.io/nautechsystems/jupyterlab:nightly; source builds via make install.

## Practical use cases and integration

Multi-venue quantitative research, live market- making/arbitrage execution, RL trading policy simulation, and studying hardened Rust+PyO3 CI/CD security.

## Community and trend evidence

32.0k stars, 3.9M+ downloads and 6,000+ Discord members reported on project site, bi-weekly signed v2.0 RC releases (rc6→rc9 Oct– Nov 2026).

## License and security

LGPL-3.0 weak copyleft; unusually rigorous supply-chain controls (SHA-pinned GH Actions, egress-allowlisted runners, SLSA provenance, Sigstore + SPDX SBOMs, OIDC Trusted Publishing, 48h advisory SLA, credential-leak patches in rc7).

## Limitations and risks

Active v2.0 RC breaking API changes (v1 deprecated/security- only); MSRV strictly tracks latest stable Rust (1.100.1); real venue latency/reconciliation edge cases still diverge from simulation (see open Kraken/IB/Lighter adapter issues); Jupyter requires log_level="ERROR" to avoid stdout hangs.

## Engineering value score

9.33 / 10 (Usefulness: 9.3 | Popularity: P2 (C:9.0) | Trend: T1 (A:10.0) — U:9.3 P:9.0 I:9.4 Q:9.6 D:9.4 C:9.0 A:10.0 N:9.4 G:9.2 R:9.4).

## Evidence and audit status

Directly browsed GitHub repo, org profile, releases (2.0.0rc9), raw quickstart.py, and open issues (github.com/nautechsystems/nautilus_trader). README, quickstart.py, security controls, and RC breaking changes verified; raw Cargo.toml and runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
