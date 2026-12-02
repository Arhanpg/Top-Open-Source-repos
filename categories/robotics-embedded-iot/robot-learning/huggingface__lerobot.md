---
repository: huggingface/lerobot
url: https://github.com/huggingface/lerobot
category: robotics-embedded-iot
subcategory: robot-learning
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P2 / T1 / E1 / Actively developed.
---

# huggingface/lerobot

**GitHub:** [https://github.com/huggingface/lerobot](https://github.com/huggingface/lerobot)  
**Category:** robotics-embedded-iot / robot-learning  
**Source-report category:** 18. Robotics, Embedded Systems and IoT  
**Stars in report (2026-12-02):** 29,200  
**License in report:** Apache-2.0  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Pure-PyTorch end-to-end robot learning library standardizing teleoperation, dataset capture (LeRobotDataset), simulation, policy training (BC, Diffusion, VLAs, World Action Models), and real-hardware rollout from low-cost 3D- printed arms (SO-100/SO-101) to humanoids (Unitree G1).

## Why it is useful

Rapidly emerging as the shared open-source operating layer for Physical AI—backed by 300 TB of Hub datasets, disk-less LanceDB streaming, unified vector-env simulation, and interactive language-in-the-loop deployment.

## Core features

Unified Robot hardware abstraction + third-party plugin spec; LeRobotDataset (synchronized MP4 + Parquet, readable directly in JS/browser via @huggingface/lerobot); 15+ VLA & WAM models (Pi0/Pi0.5/Pi0Fast, SmolVLA, GR00T N1.7, Cosmos 3, FLUX 3 Action, LaWAM, MolmoAct2, ACT, Diffusion); lerobot-rollout deployment CLI supporting 5 strategies (base, sentry, highlight, dagger, episodic) + Real- Time Chunking (rtc) + remote inference + VLM /autosteer; Trackio local SQLite experiment tracker replacing W&B; LeLab browser UI; FSDP2/HSDP distributed training.

## Technology stack

Python >=3.12, PyTorch >=2.10 (torchvision, torchcodec/ffmpeg, accelerate, safetensors, gymnasium, einops, draccus, opencv, rerun-sdk, foxglove-sdk, rustypot, trackio), uv/Conda, LanceDB streaming, Hugging Face Jobs.

## Architecture

Four-step workflow (Teleoperate → Record → Train → lerobot-rollout Deploy) decoupling hardware drivers, Parquet/MP4 dataset streaming, policy architectures, and synchronous/RTC/remote inference controllers (RolloutController).

## Installation and quick start

pip install lerobot (plus modular extras like pip install 'lerobot[core_scripts,feetech]' or 'lerobot[training,smolvla]'); evaluate on LIBERO via lerobot-eval --policy.path=lerobot/pi0_libero_finetuned --env.type=libero.

## Practical use cases and integration

Low-cost desktop manipulation arms (SO-101), humanoid sim-to-real pipelines with NVIDIA Isaac ROS / MuJoCo / strands-robots, and reproducible VLA research.

## Community and trend evidence

~29.2k stars, 20,000+ Discord & X members (reported in release blog), 195 Hub datasets & 86 pretrained robotics checkpoints; v0.7.0 release showcased FSDP2 World Action Models.

## License and security

Apache-2.0; DAgg er / Highlight rollout modes explicitly document that software holds do not guarantee physical immobility (hardware E-stops remain mandatory).

## Limitations and risks

Steep hardware/OS dependencies (Python>=3.12, NVIDIA driver >=580.65 for default CUDA 13 wheels, macOS >=15 for MPS, ffmpeg/TorchCodec caveats on Intel Mac/Jetson); CPU training explicitly unviable; large VLAs (pi0, groot) need 24–40 GB+ VRAM.

## Engineering value score

9.47 / 10 (Usefulness: 9.5 | Popularity: P2 (C:9.4) | Trend: T1 (A:10.0) — U:9.5 P:9.2 I:9.7 Q:9.2 D:9.6 C:9.4 A:10.0 N:9.6 G:9.4 R:9.8).

## Evidence and audit status

Directly browsed GitHub repo, v0.7.0 blog, installation guide, hardware compute guide, and inference docs (github.com/huggingface/lerobot, huggingface.co/docs/lerobot/). README, dependency extras matrix, and VRAM benchmarks verified; raw pyproject.toml and runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
