# amazon-science/learning-to-generate-answers-with-citations

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/learning-to-generate-answers-with-citations
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T19:08:24+00:00

## Project purpose

This repository maintains the code for **CaLF**, with the associated ACL 2024 paper: Learning to Generate Answers with Citations via Factual Consistency Models.

## Why this project is used

Repository for CaLF: Learning to Generate Answers with Citations via Factual Consistency Models. CaLF is a weakly-supervised fine-tuning method leveraging factual consistency models to improve the quality of generated answers and their citations. [ACL 2024]

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: accelerate, bert-score, bitsandbytes, black, deepspeed, en-core-web-sm, gitpython, ipython, isort, mauve-text, nltk, peft, protobuf, pytorch_lightning, rouge-score, sacrebleu, sentence_transformers, sentencepiece, shap, spacy, transformers
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/constants.py, src/data/data_module.py, src/data/data_processor.py, src/data/template_formatter.py

## Setup and usage

- Installation: Install relevant packages within a new conda environment by calling the installation script from the root directory:
- Installation: ./bin/installation/install.sh
- Installation: Download the AlignScore factual consistency model and place it into the expected folder by calling the following script:
- Installation: ./bin/installation/download_fcm.sh

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/learning-to-generate-answers-with-citations/blob/main/README.md
- README SHA: f945a7dae6585ad3a3a5fff3caa2931cd5f8b9c1
- Manifests: requirements.txt
- Sampled source files: src/constants.py, src/data/data_module.py, src/data/data_processor.py, src/data/template_formatter.py
- Git tree state: captured
- Evidence fingerprint: e7f733841dbf07bf5f54299f343b5a4f7275d00d9478acb9d462c072a6449b86

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
