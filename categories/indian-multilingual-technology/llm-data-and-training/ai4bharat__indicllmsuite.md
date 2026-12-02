---
repository: AI4Bharat/IndicLLMSuite
url: https://github.com/AI4Bharat/IndicLLMSuite
category: indian-multilingual-technology
subcategory: llm-data-and-training
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P4 / T2 / E1 / Research prototype.
---

# AI4Bharat/IndicLLMSuite

**GitHub:** [https://github.com/AI4Bharat/IndicLLMSuite](https://github.com/AI4Bharat/IndicLLMSuite)  
**Category:** indian-multilingual-technology / llm-data-and-training  
**Source-report category:** 12. Indian-Language and Multilingual Technology (Equal  
**Stars in report (2026-12-02):** 412  
**License in report:** MIT  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  
**Discovery track:** Low-star hidden gem.


## What it does

End-to-end blueprint and pipeline suite for curating clean pretraining (Sangraha Verified/Unverified/Synthetic) and instruction/safety alignment (IndicAlign) datasets across all 22 Indian languages.

## Why it is useful

Winner of the ACL 2024 Outstanding Paper Award, releasing not just datasets but the Apache Spark cleaning (Setu), translation (Setu-translate), transliteration (Setu-transliterate), 17-language NSFW word lists, Romanization dictionary, and human audit portals.

## Core features

4-stage Apache Spark Setu cleaning/dedup pipeline; 3-stage Setu- translate structure-preserving IndicTrans2 wrapper; Setu-transliterate (IndicXlit); URL Verification & Human Data Audit web portals; IndicAlign-Instruct (IndoWordNet 18 languages, Anudesh, Wiki-Chat, Dolly-T, OpenAssistant-T) and IndicAlign-Toxic refusal sets.

## Technology stack

Python (99.1%), Dockerfile (0.9%), Apache Spark, IndicTrans2, IndicXlit, 4 Git submodules (setu, setu-translate, webcorpus, sangraha-internet-archive- download).

## Architecture

Modular submodule orchestrator feeding Web/PDF/ASR raw feeds through Spark filtering, human audit portals, and synthetic translation/romanization stages.

## Installation and quick start

Clone with --recursive to fetch pinned submodules (setu, setu-translate, webcorpus, sangraha-internet-archive-download) and follow per- submodule Spark/Docker setup guides.

## Practical use cases and integration

Training sovereign/regional Indic LLMs, building clean Hindi/Marathi/Kannada/Tamil/Telugu RAG corpora, and content-moderation filtering across 17 Indian languages.

## Community and trend evidence

ACL 2024 Outstanding Paper Award; pinned flagship repo of AI4Bharat (2.1k org followers).

## License and security

MIT code license; verify downstream Hugging Face dataset terms (portions synthesized using Llama2-70B-Chat / Mistral-7B-Instruct outputs).

## Limitations and risks

No root requirements.txt or Dockerfile in parent repo (nested in submodules); no GitHub Releases; Spark cluster required at full Sangraha scale.

## Engineering value score

8.79 / 10 (Usefulness: 9.2 | Popularity: P4 (C:7.8) | Trend: T2 (A:7.5) — U:9.2 P:8.6 I:9.4 Q:8.4 D:9.0 C:7.8 A:7.5 N:9.8 G:8.4 R:9.8).

## Evidence and audit status

Directly browsed GitHub repo (github.com/AI4Bharat/IndicLLMSuite). README, submodule layout, and pipeline stages verified; inner submodule manifests and runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
