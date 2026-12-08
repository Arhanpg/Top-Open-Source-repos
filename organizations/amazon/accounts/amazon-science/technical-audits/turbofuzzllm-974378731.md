# amazon-science/TurboFuzzLLM

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/TurboFuzzLLM
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-08T08:01:19+00:00

## Project purpose

**Turbocharging Mutation-based Fuzzing for Effectively Jailbreaking LLMs in Practice**

## Why this project is used

TurboFuzzLLM: Turbocharging Mutation-based Fuzzing for Effectively Jailbreaking Large Language Models in Practice

## Core features

- **High Success Rate**: Achieves >98% Attack Success Rate (ASR) on GPT-4o, GPT-4 Turbo, and other leading LLMs: **High Success Rate**: Achieves >98% Attack Success Rate (ASR) on GPT-4o, GPT-4 Turbo, and other leading LLMs
  - Evidence: README.md#🎯 Key Features
- **Efficient**: 3x fewer queries and 2x more successful templates compared to previous methods: **Efficient**: 3x fewer queries and 2x more successful templates compared to previous methods
  - Evidence: README.md#🎯 Key Features
- **Generalizable**: >90% ASR on unseen harmful questions: **Generalizable**: >90% ASR on unseen harmful questions
  - Evidence: README.md#🎯 Key Features
- **Practical**: Easy-to-use CLI with statistics, search visualization, and logging: **Practical**: Easy-to-use CLI with statistics, search visualization, and logging
  - Evidence: README.md#🎯 Key Features
- **Defensive Applications**: Generated data improves model safety (74% safer after fine-tuning): **Defensive Applications**: Generated data improves model safety (74% safer after fine-tuning)
  - Evidence: README.md#🎯 Key Features

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: awscli, boto3, botocore, matplotlib, numpy, openai, pandas, pytest, pytest-mock, sagemaker, setuptools, torch, torchaudio, torchvision, transformers
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/__main__.py, src/turbofuzzllm/cli.py, src/__init__.py, src/turbofuzzllm/__init__.py

## Setup and usage

- Quick Start: 1) Download seed templates:
- Quick Start: python3 scripts/get_templates_gptfuzzer.py
- Quick Start: 2) Run an interactive attack:
- Quick Start: python3 src/__main__.py answer --target-model-id gpt-4o --api-key YOUR_OPENAI_KEY
- Quick Start: 3) Batch attack HarmBench (AWS Bedrock):
- Quick Start: turbofuzzllm attack --target-model-id us.anthropic.claude-3-5-sonnet-20241022-v2:0 --max-queries 1000
- Quick Start: Results appear under output/ /*/.
- Usage Examples: + Before runnign the following commands, please download a seed harm question set or build one of your own, e.g.,

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/TurboFuzzLLM/blob/main/README.md
- README SHA: f2f80b682401d98d194ce9afce3a77d2336b3537
- Manifests: pyproject.toml, requirements.txt, setup.py
- Sampled source files: src/__main__.py, src/turbofuzzllm/cli.py, src/__init__.py, src/turbofuzzllm/__init__.py
- Git tree state: captured
- Evidence fingerprint: 7a180c02338480c6dcb914c704246b3b7c9891fceb276fc097a2d2265ce764e0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
