# amazon-science/long-short-term-transformer

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/long-short-term-transformer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:37:05+00:00

## Project purpose

This is a PyTorch implementation for our NeurIPS 2021 Spotlight paper "Long Short-Term Transformer for Online Action Detection".

## Why this project is used

[NeurIPS 2021 Spotlight] Official implementation of Long Short-Term Transformer for Online Action Detection

## Core features

- Download the THUMOS'14 and TVSeries datasets.: Download the THUMOS'14 and TVSeries datasets.
  - Evidence: README.md#Option1: Prepare the features and targets by yourself.
- Extract feature representations for video frames.: Extract feature representations for video frames.
  - Evidence: README.md#Option1: Prepare the features and targets by yourself.
- For **ActivityNet** pretrained features, we use the ResNet-50 model for the RGB and optical flow inputs. We recommend to use this checkpoint in MMAction2.: For **ActivityNet** pretrained features, we use the ResNet-50 model for the RGB and optical flow inputs. We recommend to use this checkpoint in MMAction2.
  - Evidence: README.md#Option1: Prepare the features and targets by yourself.
- For **Kinetics** pretrained features, we use the ResNet-50 model for the RGB inputs. We recommend to use this checkpoint in MMAction2. We use the BN-Inception m: For **Kinetics** pretrained features, we use the ResNet-50 model for the RGB inputs. We recommend to use this checkpoint in MMAction2. We use the BN-Inception model for the optical flow inputs. We recommend to use the model here.
  - Evidence: README.md#Option1: Prepare the features and targets by yourself.
- If you want to use our dataloaders, please make sure to put the files as the following structure:: If you want to use our dataloaders, please make sure to put the files as the following structure:
  - Evidence: README.md#Option1: Prepare the features and targets by yourself.
- THUMOS'14 dataset:: THUMOS'14 dataset:
  - Evidence: README.md#Option1: Prepare the features and targets by yourself.
- TVSeries dataset:: TVSeries dataset:
  - Evidence: README.md#Option1: Prepare the features and targets by yourself.
- Create softlinks of datasets:: Create softlinks of datasets:
  - Evidence: README.md#Option1: Prepare the features and targets by yourself.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: opencv-python, scikit-image, scikit-learn, torch, torchvision, tqdm, yacs
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/__init__.py, src/rekognition_online_action_detection/__init__.py, src/rekognition_online_action_detection/config/__init__.py, src/rekognition_online_action_detection/config/defaults.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/long-short-term-transformer/blob/main/README.md
- README SHA: 260a19dc859845d4b1a5d15ed3b11d7113ff4399
- Manifests: requirements.txt
- Sampled source files: src/__init__.py, src/rekognition_online_action_detection/__init__.py, src/rekognition_online_action_detection/config/__init__.py, src/rekognition_online_action_detection/config/defaults.py
- Git tree state: captured
- Evidence fingerprint: fa4769d5532df22e1dbe51605047c277af25b521ee20fa7fb4236fee625b7c86

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
