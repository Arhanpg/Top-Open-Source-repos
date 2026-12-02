---
repository: AI4Bharat/indic-transcribe-realtime-finetune
url: https://github.com/AI4Bharat/indic-transcribe-realtime-finetune
category: indian-multilingual-technology
subcategory: asr-fine-tuning
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
language_priority: Indian-and-multilingual
verification_scope: README status/limitations, setup.sh, constraints files and LICENSE inspected
---

# AI4Bharat/indic-transcribe-realtime-finetune

**GitHub:** [https://github.com/AI4Bharat/indic-transcribe-realtime-finetune](https://github.com/AI4Bharat/indic-transcribe-realtime-finetune)  
**Category:** Indian-language and multilingual technology / ASR fine-tuning  
**Default branch:** `main`  
**Audit status:** Manual static review of the fine-tuning guide, setup script, dependency constraints and license. The repository's published test table is summarized as maintainer-reported evidence, not independently rerun here.

## Technology stack

- **Runtime:** Python 3.12; the setup script deliberately requires Python 3.12.
- **Speech model framework:** NVIDIA NeMo Toolkit 3.0.0 and a repository-provided Realtime overlay/shim package.
- **Model architecture:** Cache-aware FastConformer with RNNT and CTC heads.
- **Training / inference:** PyTorch with CUDA; the setup guide documents GPU requirements for training and strongly recommends a CUDA GPU for evaluation.
- **Data / audio:** NumPy, PyArrow, SoundFile, soxr, Lhotse, SentencePiece, WebRTC VAD, FFmpeg and libsndfile.
- **Validation / configuration:** Pydantic, JSON Schema, PyYAML, Jinja2 and package-specific contract/data/finetune components.
- **Dependency evidence:** `scripts/setup.sh`, `constraints.txt`, `constraints-realtime.txt` and the README status table were inspected.

## Core features

- Fine-tunes the Indic-Transcribe Realtime FastConformer ASR model with RNNT and CTC heads; the README states 27 languages and one 256-token vocabulary per language.
- Offers five regimes: language-gated adapters, linear adapters, heads-only, top-N encoder layers and full fine-tuning.
- Supports streaming-consistent training with one of seven lookaheads selected per batch and validation at both the smallest and largest lookahead.
- Provides streaming evaluation with per-language WER/CER for both heads, token-emission delay against the base model and long-stream checks.
- Exports either a `.nemo` model or adapter package and includes scan, decode-parity and certification gates.
- The language-gated adapter mode is designed to preserve identical base outputs for languages not included in the fine-tuning run; the README reports a measured check for the shipped overlay.
- The setup script installs package components and NeMo, then runs environment/package doctor checks.

## Why and how it is useful

The toolkit is useful for researchers and engineers adapting a streaming Indic ASR model to selected languages or domains while checking that fine-tuning does not unintentionally damage other languages or streaming behavior. Its explicit parity and certification commands are valuable engineering patterns for multilingual model adaptation, especially where shared model parameters can cause cross-language regressions.

## Evidence and verification status

- [Upstream README and status table](https://github.com/AI4Bharat/indic-transcribe-realtime-finetune/blob/main/README.md)
- [Setup script](https://github.com/AI4Bharat/indic-transcribe-realtime-finetune/blob/main/scripts/setup.sh)
- [Dependency constraints](https://github.com/AI4Bharat/indic-transcribe-realtime-finetune/blob/main/constraints.txt)
- [Realtime-specific constraints](https://github.com/AI4Bharat/indic-transcribe-realtime-finetune/blob/main/constraints-realtime.txt)
- [Code LICENSE](https://github.com/AI4Bharat/indic-transcribe-realtime-finetune/blob/main/LICENSE)
- **Code license:** Apache-2.0.
- **Model license/provenance:** README says the weights are not part of this code repository and are distributed under the Indic Open Model License. It also states the model is derived from NVIDIA `nemotron-3.5-asr-streaming-0.6b`, with a separate OpenMDW-1.1 agreement and origin notices. Do not treat Apache-2.0 for code as the weights license.
- **Access limitation:** README states the model's Hub repository was not public at the release snapshot; downloading by model name worked only for accounts granted access.
- **Important research caveat:** The README explicitly says no fine-tune has been run to convergence with this toolkit and that no regime has been shown to improve WER. Several recipes are marked uncalibrated; two of the 27 languages lacked benchmark audio in the described checks and were run with Hindi audio under their prompts.
- Not verified: local setup, model access, convergence, independent WER/CER results, broad hardware compatibility or production readiness.
