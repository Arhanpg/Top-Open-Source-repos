---
repository: protectai/llm-guard
url: https://github.com/protectai/llm-guard
category: cybersecurity-defensive-security
subcategory: llm-security
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P3 / T3 / E3 / Archived.
---

# protectai/llm-guard

**GitHub:** [https://github.com/protectai/llm-guard](https://github.com/protectai/llm-guard)  
**Category:** cybersecurity-defensive-security / llm-security  
**Source-report category:** 15. Cybersecurity and Defensive Security  
**Stars in report (2026-12-02):** 3,200  
**License in report:** MIT  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  

**<span>Maintenance warning:</span>** The report flags this repository as archived/read-only. Do not treat it as a current production recommendation.

## What it does

Historical MIT toolkit offering 15 input scanners (prompt injection, PII anonymization, secrets, toxicity) and 20 output scanners (bias, factual consistency, deanonymization, malicious URLs) runnable locally via ONNX.

## Why it is useful

Included explicitly to prevent developers following outdated 2024–2025 RAG security tutorials from deploying an unmaintained guardrail whose Hugging Face models are no longer patched.

## Core features

Presidio + NER PII redaction/vault (Anonymize/Sensitive), ONNX GPU/CPU optimization, standalone FastAPI container (llm_guard_api), English/Chinese NER models.

## Technology stack

Python >=3.9 / 3.10+, PyTorch/ONNX Runtime, Presidio, Transformers.

## Architecture

Inline request/response filter pipeline (input_scanners → LLM → output_scanners).

## Installation and quick start

Legacy reference only (pip install llm-guard); active security guidance recommends migrating to NVIDIA-NeMo/Guardrails or Meta PurpleLlama (Prompt Guard / LlamaFirewall).

## Practical use cases and integration

Migration reference for existing deployments only; do not adopt for greenfield apps.

## Community and trend evidence

Flagged as deprecated/archived in Oct–Nov 2026 AppSec audits (appsecsanta.com, nowucca.com).

## License and security

MIT License; high maintenance risk—archived July 9, 2026 with zero future vulnerability or prompt-injection detector updates.

## Limitations and risks

Read-only archive; unmaintained Hugging Face classifiers; probabilistic filters alone are bypassable without deterministic tool-boundary auth (OPA/Cedar).

## Engineering value score

6.04 / 10 (Usefulness: 4.8 | Popularity: P3 (C:7.5) | Trend: T3 (A:0.0) — U:4.8 P:4.5 I:7.5 Q:7.2 D:8.0 C:7.5 A:0.0 N:6.5 G:6.0 R:7.0).

## Evidence and audit status

Verified via full GitHub repo archival page, scanner docs, and Oct–Nov 2026 security reviews (github.com/protectai/llm-guard, appsecsanta.com, nowucca.com). Archival status verified; runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
