---
repository: AI4Bharat/IndicConformerASR
url: https://github.com/AI4Bharat/IndicConformerASR
category: indian-multilingual-technology
subcategory: asr
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P4 / T2 / E1 / Production- oriented.
---

# AI4Bharat/IndicConformerASR

**GitHub:** [https://github.com/AI4Bharat/IndicConformerASR](https://github.com/AI4Bharat/IndicConformerASR)  
**Category:** indian-multilingual-technology / asr  
**Source-report category:** 12. Indian-Language and Multilingual Technology (Equal  
**Stars in report (2026-12-02):** 110  
**License in report:** MIT  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  
**Discovery track:** Low-star hidden gem.


## What it does

Described by AI4Bharat as India's first open-source MIT Automatic Speech Recognition (ASR) suite covering all 22 official Indian languages— addressing accuracy gaps in English-centric Whisper across low-resource Indic tongues.

## Why it is useful

Provides both a unified 600M multilingual checkpoint and 22 dedicated monolingual models deployable locally without per-minute cloud ASR fees.

## Core features

600M multilingual model (multi) + 22 monolingual checkpoints (as, bn, brx, doi, gu, hi, kn, kok, ks, mai, ml, mni, mr, ne, or, pa, sa, sat, sd, ta, te, ur); multi- softmax ASR training via AI4Bharat's custom NeMo fork; Google Colab notebook.

## Technology stack

Python >=3.10, PyTorch >=1.13.1, AI4Bharat/NeMo (nemo-v2 branch, Apache-2.0, 6,314 commits), CUDA 12.1, NVIDIA Apex, numba (Conda for RNNT), libsndfile1, ffmpeg.

## Architecture

Thin model-hub index repository paired with the AI4Bharat/NeMo Conformer multi-softmax ASR engine.

## Installation and quick start

git clone https://github.com/AI4Bharat/NeMo.git && cd NeMo && git checkout nemo-v2 && bash reinstall.sh, then download multilingual/monolingual .nemo checkpoints from Hugging Face.

## Practical use cases and integration

Indian-language voice agents, healthcare/agriculture voice intake, media transcription (Chitralekha), and offline regional call-center analytics.

## Community and trend evidence

Part of AI4Bharat's expanding speech ecosystem alongside late-Nov 2026 indic-transcribe-core/flex/realtime-finetune releases.

## License and security

MIT License (IndicConformerASR) + Apache-2.0 (AI4Bharat/NeMo); commercial-ready.

## Limitations and risks

Heavy setup friction requiring custom AI4Bharat/NeMo fork, NVIDIA Apex compilation (may require editing setup.py/deleting pyproject.toml), and WSL on Windows; repo itself contains only README.md + LICENSE.

## Engineering value score

8.58 / 10 (Usefulness: 9.3 | Popularity: P4 (C:7.2) | Trend: T2 (A:7.5) — U:9.3 P:9.0 I:9.0 Q:8.0 D:8.0 C:7.2 A:7.5 N:9.8 G:8.6 R:9.0).

## Evidence and audit status

Directly browsed both github.com/AI4Bharat/IndicConformerASR and github.com/AI4Bharat/NeMo. README, dependency chain, and model matrix verified; runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
