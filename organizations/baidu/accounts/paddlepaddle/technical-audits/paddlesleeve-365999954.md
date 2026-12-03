# PaddlePaddle/PaddleSleeve

- Company: Baidu
- Account: PaddlePaddle
- Repository: https://github.com/PaddlePaddle/PaddleSleeve
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-03T14:32:09+00:00

## Project purpose

PaddleSleeve ===

## Why this project is used

PaddleSleeve

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, C++, Rust, C, Cuda, CodeQL, Linker Script, Makefile, CMake, Shell, Cython, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: matplotlib, numpy, opencv-python, paddlepaddle_gpu, pandas, pycocotools, pygame, pypinyin, scikit_learn, scipy, tensorflow, torch, torchvision, tqdm, transformers
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: TEE/Paddle-LiTEE/TEE/encrypt_model-rs/host/src/lib.rs, TEE/Paddle-LiTEE/TEE/encrypt_model-rs/proto/src/lib.rs, TEE/Paddle-LiTEE/TEE/encrypt_model-rs/ta/src/main.rs, TEE/Paddle-LiTEE/TEE/tee_compute-rs/anyhow/src/lib.rs

## Setup and usage

No setup information established.

## Limitations and caveats

- 代码安全审计 CodeSecurity: CodeSecurity为飞桨深度学习框架提供了代码漏洞挖掘的方法与相关示例。飞桨等深度学习框架主要由Python和C++编写，可能存在堆栈溢出、数组越界等代码安全缺陷，会对框架的安全性与稳定性产生重要影响。CodeSecurity模块通过分析源代码、模糊测试等方式，充分挖掘框架中存在的安全缺陷以及规范性缺陷，并将漏洞挖掘方案贡献开源社区，以期与社区众多开发者和安全研究者一同提升飞桨框架代码的代码质量与安全性。
- 代码安全审计 CodeSecurity: 目前，CodeSecurity模块包含两个部分：
- 代码安全审计 CodeSecurity: - Fuzzing：采用atheris+libfuzzer，对PaddlePaddle API进行模糊测试，动态、快速地发现框架在运行中存在的漏洞；
- 代码安全审计 CodeSecurity: - 代码审计：基于静态分析框架CodeQL，实现针对特定漏洞类型的QL，高效、一次性地找出同类型所有漏洞。

## Evidence and provenance

- README: https://github.com/PaddlePaddle/PaddleSleeve/blob/main/README.md
- README SHA: d1e6f4e1bfad06c12c01533adb21f4270a5c1802
- Manifests: PrivBox/setup.py, Robustness/setup.py, AdvBox/attack_defence_text/requirements.txt, AdvBox/obj_detection/requirements.txt, Robustness/LaneDetection_Evaluation/requirements.txt, CodeSecurity/fuzzing/op_fuzzing/Dockerfile
- Sampled source files: TEE/Paddle-LiTEE/TEE/encrypt_model-rs/host/src/lib.rs, TEE/Paddle-LiTEE/TEE/encrypt_model-rs/proto/src/lib.rs, TEE/Paddle-LiTEE/TEE/encrypt_model-rs/ta/src/main.rs, TEE/Paddle-LiTEE/TEE/tee_compute-rs/anyhow/src/lib.rs
- Git tree state: captured
- Evidence fingerprint: 4663ffe250067f87ebc2283a5bf16c3722ef246cf62aa3aa36c6d33a5f636456

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
