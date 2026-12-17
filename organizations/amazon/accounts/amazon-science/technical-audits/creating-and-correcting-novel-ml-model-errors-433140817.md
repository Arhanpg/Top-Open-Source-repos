# amazon-science/creating-and-correcting-novel-ml-model-errors

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/creating-and-correcting-novel-ml-model-errors
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T08:46:37+00:00

## Project purpose

This repository demonstrates how to run and use Defuse - a method to train more robust models through creation and correction of novel model errors. Given a trained image classification model (classifier), Defuse generates realistically looking images which are incorrectly predicted by the classifier. Further,Defuse groups images into high-level model bugs and efficiently corrects them. With Defuse users are able to identify scenarios under which their model would fail and subsequently train a more robust model. Defuse works in three steps: identification, distillation, and correction.

## Why this project is used

This repository demonstrates how to run and use Defuse - a method to train more robust models through creation and correction of novel model errors. Given a trained image classification model (classifier), Defuse generates realistically looking images which are incorrectly predicted by the classifier. Further,Defuse groups images into high-level model bugs and efficiently corrects them. With Defuse users are able to identify scenarios under which their model would fail and subsequently train a more robust model. Defuse works in three steps: identification, distillation, and correction.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: pytorch-msssim
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: entry_point/correct_classifier.py, entry_point/train_classifier.py, entry_point/train_vae.py, entry_point/vae_model/__init__.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/creating-and-correcting-novel-ml-model-errors/blob/main/README.md
- README SHA: 2707d82c9cf17c9f3da152fc73106f37cb80996d
- Manifests: entry_point/requirements.txt
- Sampled source files: entry_point/correct_classifier.py, entry_point/train_classifier.py, entry_point/train_vae.py
- Git tree state: captured
- Evidence fingerprint: d4c2f334465809b19ebd0f3cbaef3cb3385a297f128544a1fd1616a0e165c8a2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
