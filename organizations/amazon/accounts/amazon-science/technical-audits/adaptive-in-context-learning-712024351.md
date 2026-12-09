# amazon-science/adaptive-in-context-learning

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/adaptive-in-context-learning
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T19:26:55+00:00

## Project purpose

In this work, we investigate an active learning approach for ICL, where there is a limited budget for annotating examples. We propose a model-adaptive optimization-free algorithm, termed AdaICL, which identifies examples that the model is uncertain about, and performs semantic diversity-based example selection. Diversity-based sampling improves overall effectiveness, while uncertainty sampling improves budget efficiency and helps the LLM learn new information. Moreover, AdaICL poses its sampling strategy as a Maximum Coverage problem, that dynamically adapts based on the model’s feedback and can be approximately solved via greedy algorithms.

## Why this project is used

AdaICL: Which Examples to Annotate of In-Context Learning? Towards Effective and Efficient Selection

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: algorithms.py, annotation_methods.py, get_task.py, get_task_alternative.py

## Setup and usage

- Installation: To establish the environment, run this code in the shell:
- Installation: conda env create -f selective_annotation.yml
- Installation: conda activate selective_annotation
- Installation: We follow the general setup of Votek ( ).

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/adaptive-in-context-learning/blob/main/README.md
- README SHA: 20ac1e1aceb51d671a340a6e6ee928f5f35f29cf
- Manifests: none
- Sampled source files: algorithms.py, annotation_methods.py, get_task.py, get_task_alternative.py
- Git tree state: captured
- Evidence fingerprint: 472fd1d834e0e572961a9baa82201c57a0ba2e356cf7dd58f5a21ebb7073cdaa

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
