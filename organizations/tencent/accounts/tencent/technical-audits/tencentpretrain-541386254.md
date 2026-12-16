# Tencent/TencentPretrain

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/TencentPretrain
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-16T21:50:08+00:00

## Project purpose

**English** | **中文**

## Why this project is used

Tencent Pre-training framework in PyTorch & Pre-trained Model Zoo

## Core features

- __Reproducibility__ TencentPretrain has been tested on many datasets and should match the performances of the original pre-training model implementations such a: __Reproducibility__ TencentPretrain has been tested on many datasets and should match the performances of the original pre-training model implementations such as BERT, GPT-2, ELMo, T5, CLIP.
  - Evidence: README.md#Features
- __Model modularity__ TencentPretrain is divided into the following parts: embedding, encoder, target embedding (optional), decoder (optional), and target. Ample: __Model modularity__ TencentPretrain is divided into the following parts: embedding, encoder, target embedding (optional), decoder (optional), and target. Ample modules are implemented in each part. Clear and robust interface allows users to combine modules to construct pre-training models with as few restrictions as possible.
  - Evidence: README.md#Features
- __Multimodal__ TencentPretrain supports different modalities such as text, vision, and audio.: __Multimodal__ TencentPretrain supports different modalities such as text, vision, and audio.
  - Evidence: README.md#Features
- __Model training__ TencentPretrain supports CPU mode, single GPU mode, distributed training mode, and gigantic model training with DeepSpeed.: __Model training__ TencentPretrain supports CPU mode, single GPU mode, distributed training mode, and gigantic model training with DeepSpeed.
  - Evidence: README.md#Features
- __Model zoo__ With the help of TencentPretrain, we pre-train and release models of different properties. Proper selection of pre-trained models is important to : __Model zoo__ With the help of TencentPretrain, we pre-train and release models of different properties. Proper selection of pre-trained models is important to the performances of downstream tasks.
  - Evidence: README.md#Features
- __SOTA results__ TencentPretrain supports comprehensive downstream tasks (e.g. classification and machine reading comprehension) and provides winning solutions : __SOTA results__ TencentPretrain supports comprehensive downstream tasks (e.g. classification and machine reading comprehension) and provides winning solutions of many competitions.
  - Evidence: README.md#Features
- __Abundant functions__ TencentPretrain provides abundant functions related with pre-training, such as feature extractor and text generation.: __Abundant functions__ TencentPretrain provides abundant functions related with pre-training, such as feature extractor and text generation.
  - Evidence: README.md#Features

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: argparse, numpy, packaging, regex, sentencepiece, six, torch
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: finetune/run_c3.py, finetune/run_chid.py, finetune/run_classifier.py, finetune/run_classifier_cv.py

## Setup and usage

- Quickstart: This section uses several commonly-used examples to demonstrate how to use TencentPretrain. More details are discussed in Instructions section. We firstly use BERT (a text pre-training model) on book review sentiment classification dataset. We pre-train model on book review corpus and then fine-tune it on book review sentiment classification datase
- Quickstart: The format of the corpus for BERT is as follows (one sentence per line and documents are delimited by empty lines)：
- Quickstart: The book review corpus is obtained from book review sentiment classification dataset. We remove labels and split a review into two parts from the middle to construct a document with two sentences (see *book_review_bert.txt* in *corpora* folder).
- Quickstart: The format of the classification dataset is as follows:
- Quickstart: Label and instance are separated by \t . The first row is a list of column names. The label ID should be an integer between (and including) 0 and n-1 for n-way classification.
- Quickstart: We use Google's Chinese vocabulary file *models/google_zh_vocab.txt*, which contains 21128 Chinese characters.
- Quickstart: We firstly pre-process the book review corpus. In the pre-processing stage, the corpus needs to be processed into the format required by the specified pre-training model (*--data_processor*):
- Quickstart: python3 preprocess.py --corpus_path corpora/book_review_bert.txt --vocab_path models/google_zh_vocab.txt \

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Tencent/TencentPretrain/blob/main/README.md
- README SHA: 775dff6a326e08c44fb710441a4edd0d3cd17408
- Manifests: requirements.txt
- Sampled source files: finetune/run_c3.py, finetune/run_chid.py, finetune/run_classifier.py, finetune/run_classifier_cv.py
- Git tree state: captured
- Evidence fingerprint: d06acefb3d6fbe4c43f5ed469cf9f5ce393f9d308730906144b9870ac3bb6d83

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
