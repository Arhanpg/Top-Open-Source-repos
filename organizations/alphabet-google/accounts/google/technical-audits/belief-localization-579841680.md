# google/belief-localization

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/belief-localization
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T20:06:26+00:00

## Project purpose

This repository includes code for the paper Does Localization Inform Editing? Surprising Differences in Causality-Based Localization vs. Knowledge Editing in Language Models. It is built on top of code from the MEMIT repository here.

## Why this project is used

This repository includes code for the paper "Does Localization Inform Editing? Surprising Differences in Where Knowledge Is Stored vs. Can Be Injected in Language Models."

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: accelerate, allennlp, click, datasets, einops, higher, hydra-core, jsonlines, matplotlib, numpy, python-dotenv, seaborn, spacy, tensorboard, tokenizers, torch, transformers, unidecode, wandb
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

- Installation: For needed packages, first create a virtual environment via python3 -m venv env and activate it (source env/bin/activate).
- Installation: Then, install an appropriate version of torch for your system. Next, install the remaining requirements:
- Installation: pip install -r requirements.txt
- Installation: python -c "import nltk; nltk.download('punkt')"

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/belief-localization/blob/main/README.md
- README SHA: c421534dbe8973e8ef79bbb2a15771a670d328c6
- Manifests: third_party/requirements.txt, third_party/baselines/mend/requirements.txt, third_party/baselines/kn/knowledge_neurons/requirements.txt, third_party/baselines/kn/knowledge_neurons/setup.py
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 92eb681be264e28b339d36391a65deb5727338ce38431045a84675a6561d068f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
