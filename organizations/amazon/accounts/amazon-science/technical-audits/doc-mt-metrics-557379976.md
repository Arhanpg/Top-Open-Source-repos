# amazon-science/doc-mt-metrics

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/doc-mt-metrics
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T23:54:06+00:00

## Project purpose

In this work we extend state-of-the-art Machine Translation metrics, namely Prism, COMET, COMET-QE and BERTScore to the document level. Our approach is _embarassingly simple_: instead of encoding only the hypothesis and reference we also encode the previous reference sentences as context. We still compute the metric score at the sentence level but also attend to previous context.

## Why this project is used

In this work we extend state-of-the-art Machine Translation metrics, namely Prism, COMET, COMET-QE and BERTScore to the document level. Our approach is _embarassingly simple_: instead of encoding only the hypothesis and reference we also encode the previous reference sentences as context. We still compute the metric score at the sentence level but also attend to previous context.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, Batchfile, Makefile, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: coverage, jsonargparse, matplotlib, numpy, packaging, pandas, pytorch-lightning, sacrebleu, scikit-learn, scipy, sentencepiece, sphinx-markdown-tables, torch, torchmetrics, tqdm, transformers
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: bert_score/add_context.py, bert_score/bert_score/__init__.py, bert_score/bert_score/score.py, bert_score/bert_score/scorer.py

## Setup and usage

- Usage: The current repository contains code that extends the original MT metrics to document level by providing the option to encode additional context. The code is presented as an extension of the corresponding original codebase. For information on how to use each metric see the corresponding README:
- Usage: It is recommended to create an environment for this project
- Usage: conda create -n doc-metrics-env python=3.9
- Usage: conda activate doc-metrics-env

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/doc-mt-metrics/blob/main/README.md
- README SHA: df96410fd06cf8b3af54f0b7a12fd89b04d7784c
- Manifests: bert_score/requirements.txt, bert_score/setup.py, COMET/pyproject.toml, COMET/requirements.txt, COMET/docs/Makefile
- Sampled source files: bert_score/add_context.py, bert_score/bert_score/__init__.py, bert_score/bert_score/score.py, bert_score/bert_score/scorer.py
- Git tree state: captured
- Evidence fingerprint: 67baaf610498887332c449847fa3f8a8fea7a03871248996d21dbf89bac7c690

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
