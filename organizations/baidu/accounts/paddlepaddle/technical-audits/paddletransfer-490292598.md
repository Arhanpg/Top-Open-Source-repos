# PaddlePaddle/PaddleTransfer

- Company: Baidu
- Account: PaddlePaddle
- Repository: https://github.com/PaddlePaddle/PaddleTransfer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-04T12:49:13+00:00

## Project purpose

PaddleTransfer, a transfer learning tool of PaddlePaddle, provides a variety of algorithms to transfer the knowledge learned from source tasks to target task. It enables users to use the state-of-the-art transfer learning algorithms on main-stream model archtechtures.

## Why this project is used

飞桨迁移学习算法库

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: backbones/__init__.py, backbones/mobilenetv2.py, backbones/resnet.py, backbones/vit.py

## Setup and usage

- Quick Start: Users can run our demo code for a quick start
- Quick Start: python finetune.py --name [experiment_name] --train_dir [path_to_train_dir] --eval_dir [path_to_eval_dir] --model_arch [model_archtechture] --algo [finetune_algorithm] --gpu [device_for_experiment]
- Quick Start: For model_arch argument, please choose one from "resnet18", "resnet34", "resnet50", "resnet101", "resnet152", "mobilenet_v2" and "vit". And for algo argument, please choose one from "base", "mmd", "rifle", "l2sp", "delta" and "cot". Mistyping may lead to unexpected behavior.
- Quick Start: Please organize your dataset in the following format.
- Quick Start: | | |_ image_10026.JPEG
- Quick Start: If you want to finetune the ViT model, please make sure you have set the configuration file and pretrained parameters file correctly, and remember to add the corresponding argumengts(--cfg and --model_path) in your command. You can get the configuration file and pretrained model from PaddleVit.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/PaddlePaddle/PaddleTransfer/blob/main/README.md
- README SHA: 76c3581abc491cb858e9eb2baa930f052df405fc
- Manifests: setup.py
- Sampled source files: backbones/__init__.py, backbones/mobilenetv2.py, backbones/resnet.py, backbones/vit.py
- Git tree state: captured
- Evidence fingerprint: ff1cf8d611892a81267514f5890db512442d5d5ca9212e845d039a9084fc6c0a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
