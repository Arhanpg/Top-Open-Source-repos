---
repository: versity/versitygw
url: https://github.com/versity/versitygw
category: databases-storage
subcategory: object-storage
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P3 / T1 / E1 / Production-oriented.
---

# versity/versitygw

**GitHub:** [https://github.com/versity/versitygw](https://github.com/versity/versitygw)  
**Category:** databases-storage / object-storage  
**Source-report category:** 13. Databases and Storage  
**Stars in report (2026-12-02):** 3,200  
**License in report:** Apache-2.0  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

High-performance Go translation gateway exposing an AWS S3-compatible API directly over standard POSIX filesystems, ScoutFS, Azure Blob, or upstream S3 servers—enabling simultaneous POSIX file access and S3 object workflows without proprietary lock-in or AGPL constraints.

## Why it is useful

Practical Apache-2.0 replacement for MinIO in homelabs, Kubernetes clusters, and AI/HPC pipelines (collaborators include Los Alamos National Laboratory and Pawsey Supercomputing Centre), complete with GPUDirect S3-over-RDMA (vgwrdma/cuObject).

## Core features

Stateless horizontal clustering behind load balancers; POSIX transparent namespace (xattr or sidecar metadata) + versioning; standalone AWS-compatible IAM service + STS web identity federation + bucket policy conditions; optional WebGUI (-- webui :8080) with concurrent uploads; static website hosting; S3 RDMA (cuObject/hipObject); pluggable Go backends.

## Technology stack

Go 1.27.3 (go.mod, go.sum), Fiber HTTP framework, official aws- sdk-go-v2, staticcheck, govulncheck, Docker (versity/versitygw), Kubernetes OCI Helm chart.

## Architecture

Stateless Fiber HTTP(S) S3 translator routing authenticated requests through pluggable IAMService and Backend interfaces to POSIX/ScoutFS/Azure/S3 storage.

## Installation and quick start

mkdir /tmp/vgw /tmp/vers && ROOT_ACCESS_KEY=myaccess ROOT_SECRET_KEY=mysecret ./versitygw --iam- dir /tmp/vgw --webui :8080 posix --versioning-dir /tmp/vers /tmp/vgw; or Helm helm install versitygw oci://ghcr.io/versity/versitygw/charts/versitygw.

## Practical use cases and integration

Self-hosted S3 backup target for Dokploy/AFFiNE/Postgres/Iceberg, AI training-data serving over HPC POSIX filesystems, and GPU-direct object streaming.

## Community and trend evidence

Featured in Self-Host Weekly (Mar 6, 2026); frequent GPG-signed releases (v1.9→v1.11.0 Jul–Nov 2026) with .deb/.rpm/macOS/FreeBSD/ARM64 binaries and SHA-256 checksums.

## License and security

Apache-2.0; mandatory human-in-the-loop PR review, govulncheck, and verified GPG release signatures; open security/edge-case issues actively tracked (e.g., POSIX symlink-following in untrusted-writer setups #2682, multipart crash torn writes #2708).

## Limitations and risks

POSIX SSE-C encryption currently rejected (feature request #2716); concurrent multipart upload/abort race bugs under active resolution (#2693, #2570); requires external load balancer for HA.

## Engineering value score

9.17 / 10 (Usefulness: 9.4 | Popularity: P3 (C:8.0) | Trend: T1 (A:9.8) — U:9.4 P:9.5 I:9.0 Q:9.4 D:9.2 C:8.0 A:9.8 N:9.0 G:9.4 R:8.4).

## Evidence and audit status

Directly browsed GitHub repo, wiki, releases (v1.11.0), issues, and discussions (github.com/versity/versitygw). README, Go/Fiber stack, signed release binaries, and active issue edge cases verified; raw go.mod and runtime untested. ### Category 14: DevOps, Cloud and Infrastructure

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
