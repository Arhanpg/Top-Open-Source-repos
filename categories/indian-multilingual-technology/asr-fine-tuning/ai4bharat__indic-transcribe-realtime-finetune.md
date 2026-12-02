---
repository: AI4Bharat/indic-transcribe-realtime-finetune
url: https://github.com/AI4Bharat/indic-transcribe-realtime-finetune
category: indian-multilingual-technology
subcategory: asr-fine-tuning
source_report: Batch 1 discovery queue
audit_status: preliminary_readme_review
language_priority: Indian-and-multilingual
---
# AI4Bharat/indic-transcribe-realtime-finetune

**Repository:** [AI4Bharat/indic-transcribe-realtime-finetune](https://github.com/AI4Bharat/indic-transcribe-realtime-finetune)  
**Category:** indian-multilingual-technology / asr-fine-tuning  
**Dossier status:** Preliminary README review only.

## What it does
Fine-tuning toolkit for **Indic-Transcribe Realtime**: a cache-aware FastConformer ASR model with RNNT and CTC heads, 27 languages, one 256-token vocabulary per language, served in streaming mode at lookaheads from 80 ms to 3840 ms. This is an early release. Read the status section before relying on anything: several parts are unverified, and no fine-tune made with this toolkit has yet been shown to improve word error rate.

## Core features
- **indic-transcribe-realtime-finetune** — README section; details require deeper verification.
- **What it does** — README section; details require deeper verification.
- **Install** — README section; details require deeper verification.
- **Quickstart** — README section; details require deeper verification.
- **1. build and check your data (letters-only text, one language code per row); see docs/data/** — README section; details require deeper verification.
- **2. train adapters for Hindi only** — README section; details require deeper verification.
- **3. export, then check the export: licence and path scan, and decode parity with the checkpoint** — README section; details require deeper verification.
- **4. evaluate base and fine-tuned in streaming mode on your TEST split, then certify this export of this run** — README section; details require deeper verification.
- **Status** — README section; details require deeper verification.
- **Licences** — README section; details require deeper verification.

## Technology stack
- Technologies/models/languages mentioned by README: Python, NeMo, ASR, Indic, Hindi, Tamil, NumPy, Conformer, CUDA.
- Keyword matches only; manifest and actual runtime use are not yet confirmed.

## Why / how it is useful
Potentially useful for Indic speech, translation, NLP, developer integration or language-processing workflows as indicated in the README. Verify exact language coverage, model/data permissions and benchmarks before adopting.

## Evidence
- [Upstream README](https://github.com/AI4Bharat/indic-transcribe-realtime-finetune/blob/HEAD/README.md)
- README length: 11801 characters
- Headings sampled: indic-transcribe-realtime-finetune; What it does; Install; Quickstart; 1. build and check your data (letters-only text, one language code per row); see docs/data/; 2. train adapters for Hindi only; 3. export, then check the export: licence and path scan, and decode parity with the checkpoint; 4. evaluate base and fine-tuned in streaming mode on your TEST split, then certify this export of this run; Status; Licences

## Verification limits
No model weights, datasets, source code, benchmarks, language-by-language quality or license files were independently validated in this preliminary record.
