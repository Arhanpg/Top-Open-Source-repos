---
repository: AI4Bharat/MILU
url: https://github.com/AI4Bharat/MILU
category: indian-multilingual-technology
subcategory: language-understanding
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
language_priority: Indian-and-multilingual
verification_scope: README, pyproject.toml, requirements.txt and LICENSE.md inspected
---

# AI4Bharat/MILU

**GitHub:** [https://github.com/AI4Bharat/MILU](https://github.com/AI4Bharat/MILU)  
**Category:** Indian-language and multilingual technology / language understanding benchmark  
**Default branch:** `master`  
**Audit status:** Manual static review of the benchmark README, Python package metadata and license files. No model evaluation was executed.

## Technology stack

- **Language/runtime:** Python 3.8+ according to `pyproject.toml`; README examples mention Python 3.7+.
- **Evaluation framework:** EleutherAI `lm-evaluation-harness`, with MILU task configuration.
- **Model backends:** Hugging Face Transformers; vLLM is an optional evaluation backend.
- **Declared package dependencies:** PyTorch, Transformers, Datasets, Accelerate, Evaluate, Scikit-learn, SacreBLEU, Rouge Score, SentencePiece (optional), and other evaluation utilities.
- **Build:** Setuptools / wheel via PEP 517 `pyproject.toml`.
- **Licensing:** Repository code license is MIT (`LICENSE.md`); README describes the benchmark dataset as CC BY 4.0. Treat code and data grants separately.

## Core features

- Multi-task Indic-language LLM-understanding benchmark spanning **11 languages**: Bengali, English, Gujarati, Hindi, Kannada, Malayalam, Marathi, Odia, Punjabi, Tamil and Telugu.
- Covers **8 domains** and **41 subjects**, including Arts & Humanities, Business Studies, Engineering & Technology, Environmental Sciences, Health & Medicine, Law & Governance, Math & Sciences, and Social Sciences.
- Provides roughly **80,000 multiple-choice questions**; the README's language-level table totals 79,617, while another section gives an approximate 85,000 test-set description.
- Includes a validation split of 8,933 examples for few-shot evaluation.
- Supports task selection by language and evaluation through Hugging Face or vLLM backends.
- Includes language-wise question statistics and subject taxonomy to help analyze model strengths and weaknesses.

## Why and how it is useful

MILU is useful for measuring factual and culturally grounded knowledge in Indian contexts, rather than relying only on English-centric general benchmarks. It can be used to compare multilingual LLMs, identify language/domain gaps, track regressions during Indic fine-tuning and evaluate knowledge across regional subject areas.

## Evidence and verification status

- [Upstream README](https://github.com/AI4Bharat/MILU/blob/master/README.md)
- [Python project metadata](https://github.com/AI4Bharat/MILU/blob/master/pyproject.toml)
- [requirements.txt](https://github.com/AI4Bharat/MILU/blob/master/requirements.txt)
- [Code LICENSE](https://github.com/AI4Bharat/MILU/blob/master/LICENSE.md)
- Verified: runtime/package metadata, dependency declarations, task/backend usage, language list, domain/subject taxonomy, language-level question table and MIT code license.
- **Dataset terms:** README says dataset is released under CC BY 4.0; confirm the Hugging Face dataset card and any data-specific notices before redistribution or commercial use.
- Not verified: benchmark execution, model scores, dataset correctness, bias analysis, annotation quality or performance across hardware.
