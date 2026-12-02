---
repository: aquasecurity/trivy
url: https://github.com/aquasecurity/trivy
category: cybersecurity-defensive-security
subcategory: security-scanning
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P2 / T2 / E1 / Production-oriented.
---

# aquasecurity/trivy

**GitHub:** [https://github.com/aquasecurity/trivy](https://github.com/aquasecurity/trivy)  
**Category:** cybersecurity-defensive-security / security-scanning  
**Source-report category:** 15. Cybersecurity and Defensive Security  
**Stars in report (2026-12-02):** 40,000  
**License in report:** Apache-2.0  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

All-in-one defensive security scanner auditing container images, filesystems, remote Git repos, VM images, and Kubernetes clusters for OS/language CVEs, IaC misconfigurations, hardcoded secrets, software licenses, and SBOMs.

## Why it is useful

Widely adopted CI/CD and build-time supply-chain gatekeeper, particularly valuable as AI coding agents auto-generate Dockerfiles, Terraform modules, and dependency trees.

## Core features

5 targets × 5 scanners (CVE, SBOM, IaC, secret, license); --pkg- relationships direct filtering (pom.xml, yarn.lock, cargo.lock, uv.lock); JAR embedded POM license detection & Bottlerocket OS / self-contained .NET runtime scanning (v0.72+); Go/Rust binary embedded module scanning; Kubernetes Operator, GitHub Action, SARIF/VEX/CycloneDX/SPDX exports.

## Technology stack

Go 1.27.3 (cmd/trivy, pkg/, rpc/, internal/, go.mod), Alpine 3.24.3 container images, OPA Rego misconfig policies, Helm (helm/trivy).

## Architecture

Modular Go CLI/client-server engine pairing offline/cached vulnerability databases (Go Vuln DB, GHSA, vendor OS advisories) with language-specific lockfile/binary analyzers.

## Installation and quick start

brew install trivy or docker run aquasec/trivy; run trivy fs -- scanners vuln,secret,misconfig . or trivy image <img:tag>.

## Practical use cases and integration

Pull-request/build-stage container and IaC gating, SBOM generation, Kubernetes cluster auditing, and orchestration inside devsecops-radar and cdmx-in/security-review.

## Community and trend evidence

40.0k stars; routinely paired with Semgrep and TruffleHog in 2026 secure-AI-code stacks (Medium, nowucca.com, GoogleCloudPlatform/reference-harness).

## License and security

Apache-2.0; critical transparency note: Trivy experienced a March 19, 2026 security incident (pinned discussion, noted by community), and subsequently ships Sigstore .sigstore.json attestations, bom.json SBOMs, and rapid Go 1.27.3 (CVE-2026-111943 eMudhra CA distrust) / Alpine 3.24.3 patches.

## Limitations and risks

Canary builds unsafe for production; does not scan Go/Docker application logic itself (only dependencies); v0.72.0 dropped per-codename APT repos and arch-suffixed Docker tags; concurrent cold-cache runs can hit bbolt SIGBUS or Rego errors (open discussions).

## Engineering value score

9.41 / 10 (Usefulness: 9.7 | Popularity: P2 (C:9.8) | Trend: T2 (A:9.8) — U:9.7 P:9.8 I:8.6 Q:9.4 D:9.5 C:9.8 A:9.8 N:8.4 G:9.8 R:8.4).

## Evidence and audit status

Directly browsed GitHub repo, releases (v0.76.2), vulnerability.md, Go coverage docs, and discussions (github.com/aquasecurity/trivy). README, Go modules, SBOMs, and 2026 security posture verified; raw go.mod and runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
