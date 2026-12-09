# NVIDIA/NeMo-Aligner

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/NeMo-Aligner
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T19:15:36+00:00

## Project purpose

⚠️ **As of 5/15/2025, this repository is no longer actively maintained. We recommend switching to NeMo RL, a scalable and modular post-training library with seamless Hugging Face integration, Megatron Core optimizations, and uses Ray as the scheduling backbone.** ⚠️

## Why this project is used

Scalable toolkit for efficient model alignment

## Core features

- **SteerLM: Attribute Conditioned SFT as an (User-Steerable) alternative to RLHF.**: **SteerLM: Attribute Conditioned SFT as an (User-Steerable) alternative to RLHF.**
  - Evidence: README.md#Key Features
- Llama3-70B-SteerLM-Chat aligned with NeMo-Aligner.: Llama3-70B-SteerLM-Chat aligned with NeMo-Aligner.
  - Evidence: README.md#Key Features
- Corresponding reward model Llama3-70B-SteerLM-RM.: Corresponding reward model Llama3-70B-SteerLM-RM.
  - Evidence: README.md#Key Features
- Learn more at our SteerLM and HelpSteer2 papers.: Learn more at our SteerLM and HelpSteer2 papers.
  - Evidence: README.md#Key Features
- **Supervised Fine Tuning**: **Supervised Fine Tuning**
  - Evidence: README.md#Key Features
- **Reward Model Training**: **Reward Model Training**
  - Evidence: README.md#Key Features
- **Reinforcement Learning from Human Feedback using the PPO Algorithm**: **Reinforcement Learning from Human Feedback using the PPO Algorithm**
  - Evidence: README.md#Key Features
- Llama3-70B-PPO-Chat aligned with NeMo-Aligner using TRT-LLM.: Llama3-70B-PPO-Chat aligned with NeMo-Aligner using TRT-LLM.
  - Evidence: README.md#Key Features
- **Reinforcement Learning from Human Feedback using the REINFORCE Algorithm**: **Reinforcement Learning from Human Feedback using the REINFORCE Algorithm**
  - Evidence: README.md#Key Features
- Llama-3.1-Nemotron-70B-Instruct aligned with NeMo-Aligner using TRT-LLM.: Llama-3.1-Nemotron-70B-Instruct aligned with NeMo-Aligner using TRT-LLM.
  - Evidence: README.md#Key Features
- **Direct Preference Optimization** as described in Direct Preference Optimization: Your Language Model is Secretly a Reward Model: **Direct Preference Optimization** as described in Direct Preference Optimization: Your Language Model is Secretly a Reward Model
  - Evidence: README.md#Key Features
- Llama3-70B-DPO-Chat aligned with NeMo Aligner.: Llama3-70B-DPO-Chat aligned with NeMo Aligner.
  - Evidence: README.md#Key Features
- **Self-Play Fine-Tuning (SPIN)** as described in Self-Play Fine-Tuning Converts Weak Language Models to Strong Language Models: **Self-Play Fine-Tuning (SPIN)** as described in Self-Play Fine-Tuning Converts Weak Language Models to Strong Language Models
  - Evidence: README.md#Key Features

## Technology stack

- Languages: Python, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Jinja2, jsonlines
- Build/package tools: Docker build configuration, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: conftest.py, nemo_aligner/__init__.py, nemo_aligner/algorithms/__init__.py, nemo_aligner/algorithms/critic_server_trainer.py

## Setup and usage

- Quick start inside NeMo container: NeMo Aligner comes included with NeMo containers. On a machine with NVIDIA GPUs and drivers installed run NeMo container:
- Quick start inside NeMo container: docker run --gpus all -it --rm --shm-size=8g --ulimit memlock=-1 --ulimit stack=67108864 nvcr.io/nvidia/nemo:24.07
- Quick start inside NeMo container: Once you are inside the container, NeMo-Aligner is already installed and together with NeMo and other tools can be found under /opt/ folder.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/NeMo-Aligner/blob/main/README.md
- README SHA: 8c942f87516db346c7d2399164f441bc29f3f626
- Manifests: Dockerfile, pyproject.toml, setup.py, setup/requirements.txt
- Sampled source files: conftest.py, nemo_aligner/__init__.py, nemo_aligner/algorithms/__init__.py, nemo_aligner/algorithms/critic_server_trainer.py
- Git tree state: captured
- Evidence fingerprint: 84bcbfab84c36af09ed5328e929d659ee73808c1156ec3c76907360ba8f0036e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
