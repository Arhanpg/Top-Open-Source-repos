---
repository: psviderski/uncloud
url: https://github.com/psviderski/uncloud
category: devops-cloud-infrastructure
subcategory: container-deployment
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P3 / T1 / E2 / Beta.
---

# psviderski/uncloud

**GitHub:** [https://github.com/psviderski/uncloud](https://github.com/psviderski/uncloud)  
**Category:** devops-cloud-infrastructure / container-deployment  
**Source-report category:** 14. DevOps, Cloud and Infrastructure  
**Stars in report (2026-12-02):** 5,600  
**License in report:** Apache-2.0  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



> Classification note: The report lists this under category 14 (DevOps, Cloud and Infrastructure); this dossier is filed under DevOps / Cloud / Infrastructure because the report's own description identifies its primary role as infrastructure/deployment.

## What it does

Lightweight CLI and machine daemon deploying containerized Docker Compose apps across bare-metal servers or low-cost VPS nodes with automatic HTTPS, service discovery, and cross-host networking—bridging single- host Docker and complex Kubernetes.

## Why it is useful

Avoids both Kubernetes operational weight and the exposed web control-plane attack surface that generated dozens of critical 2026 advisories across GUI PaaS panels.

## Core features

Automatic WireGuard mesh assigning per-host container subnets (10.210.x.0/24); peer-to-peer cluster state sync via uncloud-corrosion (CRDT SQLite— zero quorum/control-plane SPOF); distributed Caddy reverse proxy sharing Let's Encrypt TLS certificates across nodes; familiar Docker Compose + uc deploy CLI over SSH/gRPC; GitHub Action (uncloud-action).

## Technology stack

Go (go.mod, go.sum, uncloudd daemon), Docker Engine, Caddy, WireGuard, Corrosion (CRDT SQLite), gRPC over SSH.

## Architecture

Decentralized mesh where every node runs uncloudd + uncloud-corrosion + Caddy, letting uc connect to any surviving machine over SSH to control the entire cluster.

## Installation and quick start

brew install psviderski/tap/uncloud (or curl -fsS https://get.uncloud.run/install.sh | sh), then uc machine init root@<ip> and uc run -p app.example.com:8000/https image/my-app.

## Practical use cases and integration

Solo-developer/startup multi-VPS production deployments migrating off Fly.io/Heroku at minimal RAM overhead.

## Community and trend evidence

Spotlighted in Self-Host Weekly (Mar 6, 2026); 5.6k stars with active GitHub Discussions comparing against Kamal, Coolify, and Dokploy.

## License and security

Apache-2.0; communicates over SSH/WireGuard with no exposed web admin UI; note: does not automate underlying OS hardening/patching (remains user responsibility).

## Limitations and risks

Pre-1.0 beta status (occasional breaking changes between releases); automatic rollback on failure still upcoming; CLI-centric rather than push-to- deploy GUI.

## Engineering value score

8.93 / 10 (Usefulness: 9.0 | Popularity: P3 (C:8.0) | Trend: T1 (A:9.4) — U:9.0 P:9.2 I:9.0 Q:9.0 D:8.8 C:8.0 A:9.4 N:9.2 G:8.8 R:8.8).

## Evidence and audit status

Directly browsed GitHub repo and discussions (github.com/psviderski/uncloud). README, Go/WireGuard/Corrosion architecture, and pre-1.0 limitations verified; raw go.mod and runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
