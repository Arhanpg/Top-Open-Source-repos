---
repository: peterldowns/localias
url: https://github.com/peterldowns/localias
category: developer-productivity-utilities
subcategory: local-development-networking
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P3 / T3 / E2 / Production-oriented.
---

# peterldowns/localias

**GitHub:** [https://github.com/peterldowns/localias](https://github.com/peterldowns/localias)  
**Category:** developer-productivity-utilities / local-development-networking  
**Source-report category:** 16. Developer Productivity and Engineering Utilities  
**Stars in report (2026-12-02):** 1,500  
**License in report:** MIT  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Single-binary Go utility mapping clean local HTTPS aliases (https://api.test → http://localhost:3000) by automatically updating /etc/hosts, provisioning trusted local TLS certs via embedded Caddy, and broadcasting .local domains over mDNS for instant phone testing.

## Why it is useful

Eliminates CORS mismatches, insecure-cookie differences between dev and prod, port-number memorization, and Node runtime dependencies (Hotel) in one zero-telemetry binary.

## Core features

Team-shareable .localias.yaml config; automatic local root CA generation and OS/browser trust-store installation; foreground or background daemon mode; .local mDNS LAN broadcasting for mobile/Android testing; IPv6/Vite devserver compatibility; GitHub Actions integration docs.

## Technology stack

Go (cmd/localias), embedded Caddy proxy/PKI, Nix flakes, raw Justfile directly inspected (go test, golangci-lint, nixpkgs-fmt); deps.dev verified Go module version history (v0.0.0-20251107173717-43c36196faa7) and capability analysis (8 direct, 12 indirect capabilities).

## Architecture

Go CLI spawns a Caddy proxy bound to ports 80/443, synchronizes /etc/hosts diffs via targeted sudo subshells, and advertises .local hostnames via mDNS.

## Installation and quick start

brew install peterldowns/tap/localias, go install github.com/peterldowns/localias/cmd/localias@latest, or nix profile install github:peterldowns/localias; add aliases and run localias start.

## Practical use cases and integration

Full-stack auth/OAuth cookie testing (e.g., Hono + Better Auth), testing responsive web/Android clients against local HTTPS backends over LAN Wi-Fi.

## Community and trend evidence

Stable 1.5k-star developer favorite with only 6 open issues and responsive solo maintenance.

## License and security

MIT License; 100% local with zero telemetry; requests sudo strictly for /etc/hosts, trust store, and ports 80/443 without reading user passwords.

## Limitations and risks

Requires elevated sudo privileges; Firefox and WSL require one- time manual root CA setup; open issues flag WSL2 mirrored-networking (#45) and .local mDNS inside WSL2 (#36) plus Chromium cert refresh quirk (#73).

## Engineering value score

8.56 / 10 (Usefulness: 8.8 | Popularity: P3 (C:6.8) | Trend: T3 (A:7.5) — U:8.8 P:9.2 I:8.2 Q:9.0 D:9.2 C:6.8 A:7.5 N:8.8 G:8.6 R:8.2).

## Evidence and audit status

Directly browsed GitHub repo, raw Justfile, issues, and deps.dev Go module page (github.com/peterldowns/localias, deps.dev). README, Justfile, and deps.dev capability metadata verified; raw go.mod and runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
