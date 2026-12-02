---
repository: cdmx-in/security-review
url: https://github.com/cdmx-in/security-review
category: cybersecurity-defensive-security
subcategory: security-scanning
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P4 / T4 / E2 / Actively developed.
---

# cdmx-in/security-review

**GitHub:** [https://github.com/cdmx-in/security-review](https://github.com/cdmx-in/security-review)  
**Category:** cybersecurity-defensive-security / security-scanning  
**Source-report category:** 15. Cybersecurity and Defensive Security  
**Stars in report (2026-12-02):** 34  
**License in report:** MIT  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  
**Discovery track:** Low-star hidden gem.


## What it does

Claude Code skill/plugin that runs 15+ deterministic open-source security scanners (Semgrep, Bandit, gosec, gitleaks, TruffleHog, Trivy, osv- scanner, Checkov, zizmor, Supabase/Firebase RLS checks, opt-in ZAP/nuclei), traces every candidate finding against real source code to discard untraceable hallucinations, and produces one exploitability-ranked report mapped to OWASP Top 10 2025, OWASP LLM Top 10 2026, ISO 27001/42001, GDPR, and India DPDPA 2023.

## Why it is useful

Applies a disciplined division of labor—deterministic scanners originate findings (git-history secrets, CVEs, IaC), while the LLM refutes false positives (the README cites 95% FP filtering with tools vs. 36% raw, unverified independently)— backed by candid documentation of LLM security limitations.

## Core features

Canary-verifies every scanner before trusting output (falling back to official Docker images or documented grep fallbacks if host tools are broken); full git- history secret scanning; localhost-only active DAST safety gate; optional compliance evidence appendices including India DPDPA 2023.

## Technology stack

Shell (.sh), PowerShell (.ps1), Claude Code plugin manifest (.claude- plugin/plugin.json), orchestrating zero-account open-source CLI scanners + Docker fallbacks.

## Architecture

Three-stage audit loop: (1) Canary-verify scanner inventory → (2) Execute SAST/SCA/Secret/IaC/BaaS/opt-in-DAST candidates → (3) Source-trace verification + OWASP/regulatory tagging.

## Installation and quick start

/plugin marketplace add cdmx-in/security-review && /plugin install security-audit@cdmx-security (or git clone ... && ./install.sh / ./install.ps1).

## Practical use cases and integration

Solo-developer pre-release security audits, Indian SaaS teams preparing India DPDPA 2023 / ISO 27001 evidence, and Supabase/Firebase RLS verification.

## Community and trend evidence

Early-stage 34-star hidden gem with unusually transparent threat-modeling caveats and active maintenance.

## License and security

MIT License; refuses automatic active DAST outside localhost/127.0.0.1 to prevent unauthorized scanning.

## Limitations and risks

Explicitly warns users that LLM security review misses most subtle vulnerabilities (citing 8/100 detection on known bugs in literature), outputs are non- reproducible across runs, runtime-downloaded malicious payloads are invisible, and generated appendices represent supporting evidence—not formal penetration testing or regulatory certification.

## Engineering value score

8.27 / 10 (Usefulness: 8.8 | Popularity: P4 (C:4.0) | Trend: T4 (A:8.5) — U:8.8 P:9.0 I:8.6 Q:8.2 D:9.2 C:4.0 A:8.5 N:9.2 G:8.8 R:8.6).

## Evidence and audit status

Directly browsed GitHub repo (github.com/cdmx-in/security-review). README, scanner roster, compliance scope, and documented empirical limits verified; runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
