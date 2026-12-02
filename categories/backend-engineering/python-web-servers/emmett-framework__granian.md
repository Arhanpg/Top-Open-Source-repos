---
repository: emmett-framework/granian
url: https://github.com/emmett-framework/granian
category: backend-engineering
subcategory: python-web-servers
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P3 / T1 / E1 / Production-oriented.
---

# emmett-framework/granian

**GitHub:** [https://github.com/emmett-framework/granian](https://github.com/emmett-framework/granian)  
**Category:** backend-engineering / python-web-servers  
**Source-report category:** 8. Backend Engineering  
**Stars in report (2026-12-02):** 5,800  
**License in report:** BSD-3-Clause  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Single-package Rust HTTP/1 and HTTP/2 server for Python applications supporting ASGI/3, WSGI, and its lower-overhead RSGI protocol— eliminating the Gunicorn + Uvicorn + httptools multi-dependency composition.

## Why it is useful

Delivers predictable multi-worker performance, native HTTP/2, mTLS, backpressure over streamed responses, Prometheus metrics, and Python 3.15 support in one compiled package.

## Core features

ASGI/3, WSGI, and RSGI interfaces; HTTP/1, HTTP/2, HTTPS/mTLS, WebSockets, direct static file serving, ASGI pathsend extension; lifecycle hooks (on_startup, on_shutdown, on_reload); built-in granian_* Prometheus metrics; reverse- proxy header wrappers; non-configurable backpressure on streamed responses (v2.8+).

## Technology stack

Rust (src/, Cargo.toml, raw build.rs verified calling pyo3_build_config::use_pyo3_cfgs()), Hyper, Tokio, PyO3 0.29, rustls-webpki, Python <=3.15, optional extras (uvloop, rloop, winloop, dotenv, reload, pname).

## Architecture

Rust worker processes powered by Tokio/Hyper accept sockets and bridge requests into Python event loops or threads via PyO3 (with mimalloc and Linux kernel >=5.14 net.ipv4.tcp_migrate_req socket sharing).

## Installation and quick start

pip install granian (or pip install granian[pname,uvloop]); launch FastAPI/Django via granian --interface asgi main:app.

## Practical use cases and integration

Production serving for FastAPI, Litestar, Django, Starlette, and AI inference gateway wrappers without Gunicorn process tuning.

## Community and trend evidence

Signed SSH/GPG releases shipping every 1–3 weeks through Nov 20, 2026; featured in Medium's 2026 top-20 GitHub lists (towards-agi).

## License and security

BSD-3-Clause; maintains SECURITY.md, Dependabot, and verified SSH/GPG release tags; prompt rustls-webpki bumps.

## Limitations and risks

Explicitly unsuitable for trio or gevent apps, pure-Python-only environments, or heavy debugging setups; Linux multi-worker respawn requires kernel >=5.14 + tcp_migrate_req; embedded server API remains experimental; free-threaded Python 3.13 support dropped (discussions note thread-scaling questions).

## Engineering value score

9.05 / 10 (Usefulness: 9.2 | Popularity: P3 (C:8.2) | Trend: T1 (A:9.6) — U:9.2 P:9.4 I:8.8 Q:9.4 D:8.8 C:8.2 A:9.6 N:8.8 G:9.2 R:8.6).

## Evidence and audit status

Directly browsed GitHub repo, raw build.rs, releases, PRs, and discussions (github.com/emmett-framework/granian). README, build.rs, and release logs verified; raw Cargo.toml unavailable and runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
