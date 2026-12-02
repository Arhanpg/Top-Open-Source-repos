---
repository: AI4Bharat/IndicIFEval
url: https://github.com/AI4Bharat/IndicIFEval
category: indian-multilingual-technology
subcategory: evaluation
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, LICENSE, translation/grounding Python scripts, evaluation-harness instructions and requirements inspected
---

# AI4Bharat/IndicIFEval

**GitHub:** [https://github.com/AI4Bharat/IndicIFEval](https://github.com/AI4Bharat/IndicIFEval)  
**Category:** Indian-language and multilingual technology / evaluation  
**Default branch:** `main`  
**Audit status:** Manual static review of the benchmark description, source scripts, requirements and license. No model evaluation run was performed.

## Technology stack

- **Language:** Python.
- **Evaluation:** EleutherAI `lm-evaluation-harness` with repository-provided custom task/checker configurations.
- **Data:** Hugging Face `datasets` for loading the public IndicIFEval dataset and JSON/JSONL prompt material.
- **Translation options:** Sarvam AI translation API or a local Hugging Face model, as implemented in `indicifeval-trans/translate.py`.
- **Supporting packages:** `langdetect`, `immutabledict` and `indic-nlp-library` are listed in `lm-evaluation-harness/requirements.txt`; scripts also import Hugging Face Datasets and tqdm.
- **License:** Benchmark source code is MIT. The released dataset is described as CC BY 4.0; evaluate the two grants separately.

## Core features

- Evaluates rule-verifiable instruction following for LLMs in **14 Indic languages plus English**: Assamese, Bengali, Gujarati, Hindi, Kannada, Malayalam, Marathi, Nepali, Odia, Punjabi, Sanskrit, Tamil, Telugu and Urdu.
- **IndicIFEval-Trans** translates the English IFEval instruction set into the supported Indic languages; translation can use Sarvam AI or a local Hugging Face model.
- **IndicIFEval-Ground** constructs synthetic instructions from native Indic-language source content.
- Custom task configurations integrate the benchmark with `lm-evaluation-harness`.
- Includes constraint checking for instruction types such as required/forbidden keywords, keyword frequency, letter frequency, paragraph/word constraints and constrained response formats.
- Translation rows carry quality tags (`correct` or `incorrect`) and an optional `parallel` tag for the cross-lingual aligned subset; the README instructs users to filter appropriately when reproducing reported results.
- Includes romanized task splits and normalization/checker logic for non-standard Roman-script spellings.

## Why and how it is useful

IndicIFEval is useful for comparing whether multilingual LLMs actually obey formatting, content and structural instructions in Indic languages, rather than merely producing fluent translations. It provides a reproducible evaluation target for Indic instruction tuning, multilingual alignment research, model selection and regression testing. The separation between translated prompts and prompts grounded in native Indic content is particularly important when evaluating cross-lingual generalization.

## Evidence and verification status

- [Upstream README](https://github.com/AI4Bharat/IndicIFEval/blob/main/README.md)
- [Translation implementation](https://github.com/AI4Bharat/IndicIFEval/blob/main/indicifeval-trans/translate.py)
- [Constraint verification](https://github.com/AI4Bharat/IndicIFEval/blob/main/indicifeval-trans/constraints_verification.py)
- [Native-content data processing](https://github.com/AI4Bharat/IndicIFEval/blob/main/indicifeval-ground/process_dataset.py)
- [Evaluation harness README](https://github.com/AI4Bharat/IndicIFEval/blob/main/lm-evaluation-harness/README.md)
- [Harness requirements](https://github.com/AI4Bharat/IndicIFEval/blob/main/lm-evaluation-harness/requirements.txt)
- [Code LICENSE](https://github.com/AI4Bharat/IndicIFEval/blob/main/LICENSE)
- Verified: benchmark task split, language list, task-generation paths, translation API/local-model alternatives, data loading and constraint-checking code, MIT code license and CC BY 4.0 dataset statement.
- Not verified: benchmark execution, translation accuracy, prompt correctness at scale, model scores, or any quality claims beyond the repository's published results.
