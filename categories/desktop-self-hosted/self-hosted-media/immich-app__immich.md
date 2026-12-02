---
repository: immich-app/immich
url: https://github.com/immich-app/immich
category: desktop-self-hosted
subcategory: self-hosted-media
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P1 / T1 / E1 / Production-oriented.
---

# immich-app/immich

**GitHub:** [https://github.com/immich-app/immich](https://github.com/immich-app/immich)  
**Category:** desktop-self-hosted / self-hosted-media  
**Source-report category:** 17. Desktop and Self-Hosted Software  
**Stars in report (2026-12-02):** 120,700  
**License in report:** AGPL-3.0  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

High-performance self-hosted photo and video management suite replacing Google Photos with automatic mobile backup, local facial clustering, CLIP semantic/object search, EXIF/GPS map views, LivePhoto/Ultra HDR support, and non-destructive photo editing.

## Why it is useful

Among the most widely deployed self-hosted consumer applications on GitHub, recording 416M pulls for immich-machine-learning and 332M pulls for immich- server on GitHub Packages.

## Core features

Mobile background auto-backup & deduplication; RAW, Ultra HDR (libvips previews), LivePhoto, and 360° web viewing; local facial recognition/clustering + CLIP semantic search + GPS coordinate filters; multi-user admin, public album sharing, API keys, OpenAPI 3.1 SDKs, OAuth/passkeys, and FUTO backup integrations.

## Technology stack

Monorepo combining NestJS/Node.js 26.13.1 (server/), Svelte/SvelteKit (web/), Flutter (mobile/), Python FastAPI ML microservice (machine- learning/), Rust native (native/, yuv), PostgreSQL (postgres.js v4 + vector image), pnpm, mise, OpenTofu, Docker/Kubernetes Helm charts.

## Architecture

Microservices stack pairing TypeScript NestJS API server, Python ML inference container, Postgres vector DB, and Flutter/SvelteKit clients synchronized via generated OpenAPI 3.1 contracts.

## Installation and quick start

Official Docker Compose / install.sh deployment documented at https://immich.app/ (plus Kubernetes Helm chart immich-charts with 1.84M pulls).

## Practical use cases and integration

Private family/studio photo cloud and homelab reference architecture for polyglot NestJS+SvelteKit+Flutter+Python ML teams.

## Community and trend evidence

120.7k stars; 416M+ container pulls; featured in Self- Host Weekly (Jan 2026 v2.5) and r/selfhosted (v3.3.3 celebration).

## License and security

AGPL-3.0 network copyleft; active SECURITY.md, passkey/OAuth test suites, and voluntary supporter licenses (buy.immich.app) without gating core features.

## Limitations and risks

Explicit maintainer warning to maintain a 3-2-1 backup plan; mobile app lacks user admin, 360° viewer, and tags; web UI lacks offline mode.

## Engineering value score

9.46 / 10 (Usefulness: 9.6 | Popularity: P1 (C:10.0) | Trend: T1 (A:10.0) — U:9.6 P:9.8 I:8.8 Q:9.4 D:9.4 C:10.0 A:10.0 N:9.0 G:9.0 R:9.0).

## Evidence and audit status

Directly browsed GitHub repo, GitHub Packages download counts, version worker repo, and discussions (github.com/immich-app/immich). README, monorepo layout, and package pull counts verified; raw package.json and runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
