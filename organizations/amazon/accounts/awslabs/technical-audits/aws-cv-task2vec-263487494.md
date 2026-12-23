# awslabs/aws-cv-task2vec

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-cv-task2vec
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T20:05:14+00:00

## Project purpose

This is an implementation of the Task2Vec method described in the paper Task2Vec: Task Embedding for Meta-Learning.

## Why this project is used

Official code for the paper "Task2Vec: Task Embedding for Meta-Learning" (https://arxiv.org/abs/1902.03545, ICCV 2019)

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Jupyter Notebook, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: fastcluster, hydra-core, matplotlib, numpy, omegaconf, pandas, scipy, seaborn, sklearn, torch, torchvision, tqdm
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.py, dataset/__init__.py, dataset/cifar.py, dataset/cub.py

## Setup and usage

- Quick start: To compute and embedding using task2vec, you just need to provide a dataset and a probe network, for example:
- Quick start: from task2vec import Task2Vec
- Quick start: from models import get_model
- Quick start: from datasets import get_dataset
- Quick start: dataset = get_dataset('cifar10')
- Quick start: probe_network = get_model('resnet34', pretrained=True, num_classes=10)
- Quick start: embedding = Task2Vec(probe_network).embed(dataset)
- Quick start: Task2Vec uses the diagonal of the Fisher Information Matrix to compute an embedding of the task. In this implementation

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-cv-task2vec/blob/master/README.md
- README SHA: bd63c4932287239318a0bf4675fe7bf0c9082482
- Manifests: requirements.txt
- Sampled source files: main.py, dataset/__init__.py, dataset/cifar.py, dataset/cub.py
- Git tree state: captured
- Evidence fingerprint: 6625dfd069cfa7bdaf00d952e1abc26a334c621a77062edf93c619b7d7d8a2b8

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
