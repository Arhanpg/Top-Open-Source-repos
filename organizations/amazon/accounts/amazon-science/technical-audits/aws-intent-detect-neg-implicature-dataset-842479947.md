# amazon-science/aws-intent-detect-neg-implicature-dataset

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/aws-intent-detect-neg-implicature-dataset
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T02:54:20+00:00

## Project purpose

Conversational systems often rely on embedding models for intent classification and intent clustering tasks. The advent of Large Language Models (LLMs), which enable instructional embeddings allowing one to adjust semantics over the embedding space using prompts, are being viewed as a panacea for these downstream conversational tasks. However, traditional evaluation benchmarks rely solely on task metrics that don’t particularly measure gaps related to semantic understanding. Thus, we propose an intent semantic toolkit that gives a more holistic view of intent embedding models by considering three tasks– (1) intent classification, (2) intent clustering, and (3) a novel triplet task. The triplet task gauges the model’s understanding of two semantic concepts paramount in real-world conversational systems– negation and implicature. We observe that current embedding models fare poorly in sema

## Why this project is used

Conversational systems often rely on embedding models for intent classification and intent clustering tasks. The advent of Large Language Models (LLMs), which enable instructional embeddings allowing one to adjust semantics over the embedding space using prompts, are being viewed as a panacea for these downstream conversational tasks. However, traditional evaluation benchmarks rely solely on task metrics that don’t particularly measure gaps related to semantic understanding. Thus, we propose an intent semantic toolkit that gives a more holistic view of intent embedding models by considering three tasks– (1) intent classification, (2) intent clustering, and (3) a novel triplet task. The triplet task gauges the model’s understanding of two semantic concepts paramount in real-world conversational systems– negation and implicature. We observe that current embedding models fare poorly in sema

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: InstructorEmbedding, absl-py, allennlp, bert-score, boto3, cached-path, evaluate, nltk, numpy, openai, pyinflect, pytorch-metric-learning, regex, rouge-score, sacrebleu, sentence-transformers, spacy, textacy, torch, tqdm, transformers
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: doc/conf.py, IntentSemanticEncoder/build_toolkit/brain_storm_scenarios.py, IntentSemanticEncoder/build_toolkit/calc_gpt4_acc.py, IntentSemanticEncoder/build_toolkit/generate_implicature.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/aws-intent-detect-neg-implicature-dataset/blob/main/README.md
- README SHA: 723c9d9c74e7cfce7eac4a00621a2d903c1c2cd3
- Manifests: pyproject.toml, setup.py, IntentSemanticEncoder/requirements.txt
- Sampled source files: doc/conf.py, IntentSemanticEncoder/build_toolkit/brain_storm_scenarios.py, IntentSemanticEncoder/build_toolkit/calc_gpt4_acc.py, IntentSemanticEncoder/build_toolkit/generate_implicature.py
- Git tree state: captured
- Evidence fingerprint: 63be1e89122cb35b08e876671a6df0ec7017879dccca3f1a3c74bd7e2ac0a68a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
