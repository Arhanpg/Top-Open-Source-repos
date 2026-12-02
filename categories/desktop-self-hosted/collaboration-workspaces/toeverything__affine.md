---
repository: toeverything/affine
url: https://github.com/toeverything/affine
category: desktop-self-hosted
subcategory: collaboration-workspaces
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P1 / T1 / E2 / Actively developed.
---

# toeverything/affine

**GitHub:** [https://github.com/toeverything/affine](https://github.com/toeverything/affine)  
**Category:** desktop-self-hosted / collaboration-workspaces  
**Source-report category:** 17. Desktop and Self-Hosted Software  
**Stars in report (2026-12-02):** 81,600  
**License in report:** MIT (Community Edition + CLA)  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Privacy-first, local-first collaborative workspace merging structured Notion-style block documents, multi-view databases, and Miro-style edgeless whiteboards into one self-hostable canvas with optional BYOK AI.

## Why it is useful

Builds on a high-performance Rust CRDT data engine (y-octo + OctoBase) enabling offline-first real-time collaboration without vendor cloud lock-in.

## Core features

Unified doc/edgeless whiteboard blocks (BlockSuite); local-first CRDT sync; self-hosted Docker stack supporting S3/Cloudflare R2 blob storage, OAuth 2.0/OIDC, SMTP, and BYOK AI (Anthropic, OpenAI, Gemini, Exa.ai); desktop Electron client.

## Technology stack

TypeScript, Rust (y-octo CRDT, OctoBase), Yjs, React, Electron, PostgreSQL, Redis, Docker Compose.

## Architecture

Local-first React/BlockSuite client backed by Rust CRDT storage syncing against a self-hosted AFFiNE server + Postgres + Redis + S3/filesystem blob store (minimum 4 CPU cores, 2 GB RAM).

## Installation and quick start

Self-host via official Docker Compose stack (docs.affine.pro/self-host-affine), configuring DB_DATA_LOCATION, UPLOAD_LOCATION, CONFIG_LOCATION, and creating admin at /admin.

## Practical use cases and integration

Private engineering wikis, visual architecture whiteboarding, local-first personal knowledge management, and Notion/Miro cost replacement.

## Community and trend evidence

+466 stars/day on GitHub Trending (2026-12-02); 81.6k stars; recurring sponsor/feature in Self-Host Weekly (2026).

## License and security

MIT Community Edition, requires mandatory Contributor License Agreement (CLA.md) for PRs; Enterprise Edition (SSO, rebranding, audit) planned separately.

## Limitations and risks

Enterprise features (SSO/audit) and third-party plugin ecosystem still marked "coming soon" / unpublished; requires backing up Postgres, blobs, and exported admin config separately before upgrades.

## Engineering value score

9.04 / 10 (Usefulness: 9.0 | Popularity: P1 (C:9.5) | Trend: T1 (A:9.8) — U:9.0 P:9.2 I:9.0 Q:8.8 D:8.8 C:9.5 A:9.8 N:8.8 G:8.4 R:9.0).

## Evidence and audit status

Directly browsed GitHub repo and self-hosting docs (github.com/toeverything/affine, docs.affine.pro/self-host-affine). README, stack, and self-host requirements verified; BUILDING.md unavailable and runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
