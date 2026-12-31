# aws-samples/amazon-elastic-inference-eks

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-elastic-inference-eks
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T09:58:57+00:00

## Project purpose

This repository contains resources demonstrating how to use Amazon Elastic Inference (EI) and Amazon EKS together to deliver a cost optimized, scalable solution for performing inference on video frames. More specifically, the solution herein runs containers in Amazon EKS that read a video from Amazon S3, preprocess its frames, then send the frames for object detection to a TensorFlow Serving container modified to work with Amazon EI. This computationally intensive use case showcases the advantages of using Amazon EI and Amazon EKS together to achieve accelerated inference at low cost within a scalable, containerized architecture.

## Why this project is used

Optimizing scalable ML inference workloads with Amazon Elastic Inference and Amazon EKS

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Makefile, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, numpy, opencv-python-headless, requests
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: coco_label_map.py, deploy.sh, test.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-elastic-inference-eks/blob/master/README.md
- README SHA: 0d70d8d729de8acd09c8770eb8df8716dc0f8766
- Manifests: Dockerfile, Makefile, requirements.txt
- Sampled source files: coco_label_map.py, deploy.sh, test.py
- Git tree state: captured
- Evidence fingerprint: a50182aafcd93fe4ec1cafcdbe10dcfbc1810292c195e0ba9d1b80c73635ff56

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
