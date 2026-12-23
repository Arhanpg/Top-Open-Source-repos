# Azure/DistributedDeepLearning

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/DistributedDeepLearning
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T20:26:44+00:00

## Project purpose

This repo is a tutorial on how to train a CNN model in a distributed fashion using Batch AI. The scenario covered is image classification, but the solution can be generalized for other deep learning scenarios such as segmentation and object detection.

## Why this project is used

Tutorials on running distributed deep learning on Batch AI

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell, Jupyter Notebook, Python, Dockerfile, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: HorovodKeras/src/data_generator.py, HorovodKeras/src/imagenet_keras_horovod.py, HorovodPytorch/src/imagenet_pytorch_horovod.py, HorovodTF/src/imagenet_estimator_tf_horovod.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/DistributedDeepLearning/blob/master/README.md
- README SHA: c348d5718057c749346a1496d7d6b4714ca3b23e
- Manifests: Makefile, Docker/dockerfile, HorovodKeras/Docker/Dockerfile, HorovodPytorch/Docker/Dockerfile, HorovodTF/Docker/Dockerfile
- Sampled source files: HorovodKeras/src/data_generator.py, HorovodKeras/src/imagenet_keras_horovod.py, HorovodPytorch/src/imagenet_pytorch_horovod.py, HorovodTF/src/imagenet_estimator_tf_horovod.py
- Git tree state: captured
- Evidence fingerprint: 98b4dbc8061666315dd87b67f5e1a752986a8a4a2ed6782afcd6aea86d28d8f7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
