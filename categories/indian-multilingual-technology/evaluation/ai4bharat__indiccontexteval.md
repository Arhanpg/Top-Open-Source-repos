---
repository: AI4Bharat/IndicContextEval
url: https://github.com/AI4Bharat/IndicContextEval
category: indian-multilingual-technology
subcategory: evaluation
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: readme_review_only
audit_date: 2026-12-03
verification_scope: README and published result CSV inspected; evaluation scripts are explicitly marked as not yet released in the README
---

# AI4Bharat/IndicContextEval

**GitHub:** [https://github.com/AI4Bharat/IndicContextEval](https://github.com/AI4Bharat/IndicContextEval)  
**Category:** Indian-language and multilingual technology / speech-model evaluation  
**Default branch:** `main`  
**Audit status:** Manual static review of the benchmark description and published result tables. The README says build/evaluation scripts are forthcoming; no evaluator implementation or runtime test is claimed.

## Technology stack

- **Project type:** Multilingual audio benchmark, dataset release and published evaluation results; not an ASR model or serving framework.
- **Data access:** Hugging Face Datasets (`datasets.load_dataset`) for audio and benchmark examples.
- **Result artifacts:** CSV summary tables and compressed JSONL per-utterance prediction files.
- **Evaluation metric definitions:** Clamped word error rate (WER) and named-entity error rate (NEER), as described in the README.
- **Implementation stack:** No benchmark execution package or complete evaluation source was present in the inspected repository listing. The README explicitly labels evaluation scripts as “coming soon.”

## Core features

- Benchmarks contextual prompt use in AudioLLMs across **8 Indic languages**, with **56 hours** of natural speech from **555 speakers** and **23 professional domains**, according to the README.
- Defines a seven-level prompt taxonomy: L0 no context; L1 target language; L2 domain metadata; L3 audio description; L4 English-script entity list; L5 native-script entity list; L6 an adversarial, unrelated entity list.
- Provides three transcript reference variants: native script with English entity tags, native script without tags (used for WER), and native text with English entities inline.
- Publishes headline results and per-model result files for GPT-4o, Gemini 3 Flash, Gemma 3n and Sarvam Audio, and includes an IndicConformer baseline in the CSV.
- Uses a per-sample WER cap of 200% of reference length and reports NEER as the fraction of reference named entities missing or incorrect.
- The README points to an external Hugging Face dataset and supplementary prompt/domain descriptions.

## Why and how it is useful

IndicContextEval helps evaluate whether an audio-language model uses domain descriptions and entity context supplied in the prompt, rather than relying only on parametric knowledge. It is relevant when comparing context-aware ASR systems for professional vocabulary, named entities and Indian-language speech, and when testing whether entity hints improve recognition or introduce errors under adversarial context.

## Evidence and verification status

- [Upstream README](https://github.com/AI4Bharat/IndicContextEval/blob/main/README.md)
- [Published paper-results CSV](https://github.com/AI4Bharat/IndicContextEval/blob/main/results/paper_results.csv)
- [Hugging Face dataset](https://huggingface.co/datasets/AI4Bharat/IndicContextEval)
- Verified: benchmark scope, speaker/domain/hour counts as stated by project, prompt-level definitions, transcript variants, metrics and reported table values in the CSV.
- **License:** README states CC BY 4.0 for the dataset. No separate code license or evaluation implementation was present in the inspected root file listing; dataset terms should not be assumed to license absent or future code.
- **Important limitation:** the README says evaluation scripts (prompt construction and clamped-WER/NEER scoring) are “coming soon.” Results can be inspected, but the full evaluation pipeline cannot yet be independently reproduced from the files reviewed.
- Not verified: raw audio contents, annotation accuracy, reproduction of reported metrics, per-language statistical significance or comparison against additional models.
