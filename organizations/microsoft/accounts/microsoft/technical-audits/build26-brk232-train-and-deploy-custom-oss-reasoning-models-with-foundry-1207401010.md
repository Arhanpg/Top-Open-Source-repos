# microsoft/Build26-BRK232-train-and-deploy-custom-oss-reasoning-models-with-foundry

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/Build26-BRK232-train-and-deploy-custom-oss-reasoning-models-with-foundry
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T21:04:47+00:00

## Project purpose

Open-source reasoning models are powerful out of the box, but production performance comes from closing the loop. This session shows how to use **Microsoft Foundry** to collect production traces, curate them into datasets, and post-train reasoning models with reinforcement learning using **SLIME** on **Ray** — then redeploy the improved models without managing the underlying GPU infrastructure. We cover when RL post-training drives real gains versus prompting or plain SFT, and walk through the full pipeline live on stage.

## Why this project is used

Complete source code for SFT and async GRPO reinforcement learning recipes on Qwen3 models using Microsoft Foundry, Ray, and SLIME — with a multi-turn retail environment and Streamlit dashboard. From Microsoft Build 2026.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Jupyter Notebook
- Frameworks/libraries: Unknown / not established
- Dependency names: azure-ai-projects, azure-identity, azure-mgmt-cognitiveservices, azureml-core, huggingface-hub, openai, pandas, python-dotenv, requests, streamlit, tqdm
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/post-training-experimentation/debug_grader.py, src/post-training-experimentation/grader_demo.py, src/post-training-experimentation/grader_eval_helpers.py, src/post-training-experimentation/retail_grader_rft_tools_v3.py

## Setup and usage

- 🚀 Getting Started: This session demonstrates a real Foundry training run on multi-node A100 / H100 clusters. To reproduce it end-to-end you will need access to a Foundry project with attached GPU compute. Read through What's in this repo first to decide which recipe to start with.
- 🚀 Getting Started: > ⚠️ **Cloud costs apply.** Multi-node GPU training on Microsoft Foundry is expensive. Start with a small --num_rollout (RFT) or a short SFT pass to validate end-to-end before scaling out.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/Build26-BRK232-train-and-deploy-custom-oss-reasoning-models-with-foundry/blob/main/README.md
- README SHA: 53e99deda2703de897b01e5c480f16c8239510d4
- Manifests: src/requirements.txt, src/post-training-sft-recipe/requirements.txt, src/post-training-recipe/demo-artifacts/code/requirements.txt
- Sampled source files: src/post-training-experimentation/debug_grader.py, src/post-training-experimentation/grader_demo.py, src/post-training-experimentation/grader_eval_helpers.py, src/post-training-experimentation/retail_grader_rft_tools_v3.py
- Git tree state: captured
- Evidence fingerprint: b4e75bb24c7db62f2643ced94159f1e321aede1a70422abf0f308bf4980cd451

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
