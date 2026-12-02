---
repository: jingyaogong/minimind
url: https://github.com/jingyaogong/minimind
category: ai-machine-learning
subcategory: llm-training
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P1 / T1 / E2 / Actively developed.
---

# jingyaogong/minimind

**GitHub:** [https://github.com/jingyaogong/minimind](https://github.com/jingyaogong/minimind)  
**Category:** ai-machine-learning / llm-training  
**Source-report category:** 1. Artificial Intelligence and Machine Learning  
**Stars in report (2026-12-02):** 74,700  
**License in report:** Apache-2.0  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Teaches end-to-end training of a 64M dense (and 198M/A64M MoE) LLM from scratch in pure PyTorch without high-level wrapper frameworks, lowering both the compute barrier and black-box abstraction of frontier training stacks.

## Why it is useful

Unifies tokenizer training, pretraining, SFT, LoRA from scratch, DPO, PPO/GRPO/CISPO, YaRN length extrapolation, and multi-turn agentic RL (train_agent.py) in ~40k readable lines.

## Core features

Dense 64M (8 layers, 768 width, 8Q/4KV heads, 32K context, 6,400- token BPE vocab) and sparse MoE architectures aligned with Qwen3 blocks; native train_pretrain.py, train_full_sft.py, train_dpo.py, train_agent.py; OpenAI-compatible server (serve_openai_api.py) and Streamlit UI (web_demo.py); export to vLLM/Ollama/llama.cpp.

## Technology stack

Python, pure PyTorch, DDP/DeepSpeed, Streamlit, safetensors, optional SwanLab; pinned requirements.txt reviewed via third-party audit.

## Architecture

Modular directories (dataset/, model/, trainer/, scripts/) decoupling rollout engines from RL post-training; trainer_utils.py uses Python's ast module rather than eval for calculator tool-calling demos.

## Installation and quick start

git clone --depth 1 https://github.com/jingyaogong/minimind && cd minimind && pip install -r requirements.txt; run pretrained chat via ollama run jingyaogong/minimind-3 or train with cd trainer && python train_pretrain.py && python train_full_sft.py.

## Practical use cases and integration

Coursework, architecture debugging, prototyping GRPO/MoE router losses, and low-latency local agent baselines; OpenAI-API compatible with Open WebUI and Dify.

## Community and trend evidence

+557 stars/day on GitHub Trending (2026-12-02), featured in Nov 17, 2026 technical deep-dive (explainx.ai), Nov 21, 2026 security scan (mrtechking.com), YouTube Shorts, and r/AIProgrammingHardware.

## License and security

Apache-2.0 code; third-party security audit (Nov 21, 2026, commit cc9629e) reported 0 secrets, flagged 98 advisories in stale pinned requirements.txt packages (mostly unused nltk 3.8/sentence-transformers 2.3.1, plus 4 high in transformers 4.57.6), noted torch.load risks on .pth files (<PyTorch 2.6), and warned serve_openai_api.py binds all interfaces without auth; some external datasets carry non- commercial terms.

## Limitations and risks

Author time/cost estimates (~2.31h / ~3 RMB on one RTX 3090) are self-reported, not independently audited; small 6,400 vocab inflates token count on English prose; unsuitable as a general production assistant vs. larger pretrained weights.

## Engineering value score

8.53 / 10 (Usefulness: 8.5 | Popularity: P1 (C:9.0) | Trend: T1 (A:9.0) — full vector U:8.5 P:8.0 I:8.5 Q:8.5 D:8.5 C:9.0 A:9.0 N:9.0 G:7.5 R:10.0).

## Evidence and audit status

Primary repo README, site docs, and third-party source/dependency audit (github.com/jingyaogong/minimind, jingyaogong.github.io/minimind/, explainx.ai, mrtechking.com). README, folder tree, and secondary requirements.txt/trainer_utils.py review verified; runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
