# amazon-science/network-deconvolution-pp

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/network-deconvolution-pp
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T09:15:09+00:00

## Project purpose

Inspired by two basic mechanisms in animal visual systems, we introduce a feature transform technique that imposes invariance properties in the training of deep neural networks. The resulting algorithm requires less parameter tuning, trains well with an initial learning rate 1.0, and easily generalizes to different tasks. We enforce scale invariance with local statistics in the data to align similar samples generated in diverse situations. To accelerate convergence, we enforce a GL(n)-invariance property with global statistics extracted from a batch that the gradient descent solution should remain invariant under basis change. Tested on ImageNet, MS COCO, and Cityscapes datasets, our proposed technique requires fewer iterations to train, surpasses all baselines by a large margin, seamlessly works on both small and large batch size training, and applies to different computer vision tasks 

## Why this project is used

Inspired by two basic mechanisms in animal visual systems, we introduce a feature transform technique that imposes invariance properties in the training of deep neural networks. The resulting algorithm requires less parameter tuning, trains well with an initial learning rate 1.0, and easily generalizes to different tasks. We enforce scale invariance with local statistics in the data to align similar samples generated in diverse situations. To accelerate convergence, we enforce a GL(n)-invariance property with global statistics extracted from a batch that the gradient descent solution should remain invariant under basis change. Tested on ImageNet, MS COCO, and Cityscapes datasets, our proposed technique requires fewer iterations to train, surpasses all baselines by a large margin, seamlessly works on both small and large batch size training, and applies to different computer vision tasks 

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python, Cuda, C++, Shell, Dockerfile, C
- Frameworks/libraries: Unknown / not established
- Dependency names: diffdist, mlperf-compliance, numpy, opencv-python, scipy, tensorboard, tensorflow, torch, torchvision, yacs
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Classification/main.py, Classification/arg_parser.py, Classification/gen_cmd.py, Classification/imagenet_loader.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/network-deconvolution-pp/blob/main/README.md
- README SHA: 4f7e9fef0aaacfbd081fbf93a135cde87468cc52
- Manifests: Classification/requirements.txt, MaskRCNN/Dockerfile, MaskRCNN/pytorch/Dockerfile, MaskRCNN/pytorch/requirements.txt, MaskRCNN/pytorch/setup.py, MaskRCNN/pytorch/docker/Dockerfile
- Sampled source files: Classification/main.py, Classification/arg_parser.py, Classification/gen_cmd.py, Classification/imagenet_loader.py
- Git tree state: captured
- Evidence fingerprint: 32f91183bc9f63b47ad245135eed484cf6cca49416294d1b694235b97bc1b3f2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
