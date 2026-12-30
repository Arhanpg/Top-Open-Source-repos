# microsoft/Build26-BRK231-deploy-observe-learn-reinforcement-learning-for-production-agents

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/Build26-BRK231-deploy-observe-learn-reinforcement-learning-for-production-agents
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T21:03:28+00:00

## Project purpose

Improve a multi-tool AI agent using SFT distillation and reinforcement fine-tuning (RFT). Starting with a 6-tool retail customer service agent that struggles with complex business rules, this session shows how fine-tuned models dramatically outperform base models — with Qwen3-32B RFT achieving 86.9% quality, beating even the GPT-5.4 teacher model (64.5%).

## Why this project is used

Sample code for improving multi-tool AI agents using SFT distillation and reinforcement fine-tuning — Qwen3-32B RFT achieving 86.9% quality on a retail customer service agent. From Microsoft Build 2026.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Bicep, HTML, Jupyter Notebook, PowerShell, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: azure-ai-agents, azure-ai-agentserver-core, azure-ai-agentserver-responses, azure-ai-projects, azure-identity, httpx, ipykernel, jupyter, openai, openai-agents, pandas, python-dotenv, requests
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: deploy/src/retail-gpt-4-1-finetuned/main.py, deploy/src/retail-gpt-4-1-mini-finetuned/main.py, deploy/src/retail-gpt-4-1-mini/main.py, deploy/src/retail-gpt-4-1-nano-finetuned/main.py

## Setup and usage

- 🏫 Getting started in a guided session: To get started in a guided lab session:
- 🏫 Getting started in a guided session: - Open this repo in a Codespace (click the green **Code** button → **Create a Codespace**)
- 🏫 Getting started in a guided session: - Run pip install -r requirements.txt to install dependencies
- 🏫 Getting started in a guided session: - Follow along with the notebooks in src/notebooks/ as the instructor demonstrates each phase
- 🏠 Getting started in your own environment: If you're following these steps at your own pace:
- 🏠 Getting started in your own environment: - Clone this repository
- 🏠 Getting started in your own environment: - Install Python 3.12+ and run pip install -r requirements.txt
- 🏠 Getting started in your own environment: - Install Azure CLI (az) and Azure Developer CLI (azd) >= 1.25.x

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/Build26-BRK231-deploy-observe-learn-reinforcement-learning-for-production-agents/blob/main/README.md
- README SHA: bf5c89ead5f0e8e17360ffc0f670b9ef0cee9727
- Manifests: requirements.txt, deploy/src/retail-gpt-4-1-finetuned/Dockerfile, deploy/src/retail-gpt-4-1-finetuned/requirements.txt, deploy/src/retail-gpt-4-1-mini-finetuned/Dockerfile, deploy/src/retail-gpt-4-1-mini-finetuned/requirements.txt, deploy/src/retail-gpt-4-1-mini/Dockerfile
- Sampled source files: deploy/src/retail-gpt-4-1-finetuned/main.py, deploy/src/retail-gpt-4-1-mini-finetuned/main.py, deploy/src/retail-gpt-4-1-mini/main.py, deploy/src/retail-gpt-4-1-nano-finetuned/main.py
- Git tree state: captured
- Evidence fingerprint: a7c0bc83714e18be27e9147326e6f6bc5429d4f54c436c57cf232dd87d0e5c66

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
