---
repository: NVIDIA/garak
url: https://github.com/NVIDIA/garak
category: cybersecurity-defensive-security
subcategory: llm-security-testing
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P2 / T1 / E1 / Actively developed.
---

# NVIDIA/garak

**GitHub:** [https://github.com/NVIDIA/garak](https://github.com/NVIDIA/garak)  
**Category:** cybersecurity-defensive-security / llm-security-testing  
**Source-report category:** 15. Cybersecurity and Defensive Security  
**Stars in report (2026-12-02):** 10,300  
**License in report:** Apache-2.0  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Open-source generative AI red-teaming and vulnerability scanner ("nmap for LLMs") that systematically probes bare models, RAG chatbots, guardrails, and agents for jailbreaks, prompt injection, XSS, data leakage, hallucination, and toxicity.

## Why it is useful

Standardizes pre-deployment adversarial assessment across local and cloud LLMs, producing CWE-mapped JSONL hit logs (CWE-1427, CWE-1426, CWE-200, CWE-79) ingestible by DefectDojo and CI gates.

## Core features

Pluggable 6-component pipeline (generators, probes, detectors, buffs, harnesses, evaluators); supports Hugging Face, Ollama, GGUF/llama.cpp, OpenAI, Anthropic, Bedrock, NIM, LiteLLM, LangChain, NeMo Guardrails, REST/WebSocket apps; probes include dan, promptinject, encoding, latentinjection, leakreplay, packagehallucination, xss, malwaregen.

## Technology stack

Python >=3.11,<=3.14, PyPI (garak), DefectDojo parser (0.15.x schema), GitHub Marketplace Action (garak-llm-vulnerability-scanner-action).

## Architecture

Modular plugin directories (garak/generators, probes, detectors, buffs, harnesses, evaluators) where base.py defines uniform extension contracts.

## Installation and quick start

python -m pip install -U garak; list probes via garak -- list_probes; run scan via garak --target_type ollama --target_name <model> --spec probes.promptinject.

## Practical use cases and integration

CI/CD pre-release model vetting paired with runtime guardrails (NeMo Guardrails), OWASP LLM Top 10 compliance reporting, and DefectDojo AppSec tracking.

## Community and trend evidence

10.3k stars; recommended in nowucca.com (Nov 2026), Ai-Security-radar- (Quality Score 87/100), DefectDojo docs, and DEF CON talks.

## License and security

Apache-2.0; strictly defensive pre-deploy assessment (measures weaknesses, does not enforce runtime blocks).

## Limitations and risks

Produces point-in-time report cards rather than live runtime defense; older tutorials use deprecated --model_type flags instead of --target_type; requires provider API keys for hosted targets.

## Engineering value score

9.14 / 10 (Usefulness: 9.3 | Popularity: P2 (C:8.8) | Trend: T1 (A:9.4) — U:9.3 P:9.2 I:9.2 Q:9.0 D:9.0 C:8.8 A:9.4 N:9.2 G:9.2 R:9.0).

## Evidence and audit status

Directly browsed GitHub repo, garak.ai, NVIDIA Guardrails docs, and DefectDojo parser docs (github.com/NVIDIA/garak). README, plugin architecture, and Python constraints verified; raw manifest and runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
