---
repository: sarvamai/llm_intent_entity
url: https://github.com/sarvamai/llm_intent_entity
category: indian-multilingual-technology
subcategory: intent-and-entity
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
language_priority: Indian-and-multilingual
verification_scope: README, pyproject.toml and uv.lock inspected
---

# sarvamai/llm_intent_entity

**GitHub:** [https://github.com/sarvamai/llm_intent_entity](https://github.com/sarvamai/llm_intent_entity)  
**Category:** Indian-language and multilingual technology / ASR intent and entity evaluation  
**Default branch:** `main`  
**Audit status:** Manual static review of purpose, package metadata and lockfile. No Vertex AI request or evaluation batch was run.

## Technology stack

- **Runtime:** Python 3.12+; README setup uses `uv` virtual environments and `uv pip sync uv.lock`.
- **LLM evaluation:** Google Vertex AI / Gemini API.
- **Indic text processing:** Indic NLP Library.
- **Data processing:** Pandas, NumPy, Joblib, JSON Lines and tqdm.
- **Cloud integrations:** Google Sheets via gspread; Vertex AI credentials are required for model requests.
- **Other declared dependencies:** OpenAI Python client, Transformers and Pydantic.
- **Packaging:** Setuptools with PEP 621 `pyproject.toml`; locked dependency graph in `uv.lock`.
- **License:** No root LICENSE file appeared in the inspected repository listing; license is unknown/not verified.

## Core features

- Evaluates ASR output for semantic meaning preservation rather than only surface text similarity.
- **Intent score:** strict binary score (0/1) indicating whether the core utterance meaning is preserved.
- **Entity score:** score from 0 to 1 representing the proportion of key people, places, organizations, dates, numbers and other entities correctly retained.
- Accepts CSV or JSONL datasets with ground truth, ASR output, audio path, language and optional context fields.
- Produces a main results CSV, LLM evaluation logs, failed-request records and optional Google Sheets output.
- README describes text normalization for Hindi, Bengali, Tamil, Telugu, Gujarati, Kannada, Malayalam, Marathi, Odia, Punjabi and English.

## Why and how it is useful

The project is useful when comparing ASR systems for real-world workflows where preserving user intent and named entities matters more than exact word matching. It can complement WER/CER with semantic error analysis for voice commands, names, addresses, numbers and multilingual conversations. Because it relies on a hosted LLM evaluator, it introduces API cost, latency, credential and judge-consistency considerations that should be reported alongside its scores.

## Evidence and verification status

- [Upstream README](https://github.com/sarvamai/llm_intent_entity/blob/main/README.md)
- [pyproject.toml](https://github.com/sarvamai/llm_intent_entity/blob/main/pyproject.toml)
- [uv.lock](https://github.com/sarvamai/llm_intent_entity/blob/main/uv.lock)
- Verified: install instructions, Python version, package dependencies, dataset schema, intent/entity scoring definitions, output artifacts and README language list.
- **License:** not verified; no root LICENSE appeared in the repository root listing inspected.
- Not verified: model prompts' calibration, evaluator agreement with human raters, cross-language score comparability, API request cost/latency, or benchmark execution.
