# aws-samples/sample-industryllm-mlops

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-industryllm-mlops](https://github.com/aws-samples/sample-industryllm-mlops)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-industryllm-mlops/blob/main/README.md)
- README blob SHA: c7ac8567f0796f252b9f6fccabd0315588cc5c6a
- README bytes captured: 12507
- README truncated at capture limit: False
- Repository ID: 1276125232
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Notebook-driven MLOps lab for domain-specific LLM fine-tuning: a 5-phase JupyterLab + boto3 walkthrough (setup, data prep, QLoRA train/merge/deploy, eval, testing) comparing a frontier model (Claude), a base open model (Qwen3), and a fine-tuned model on the same tasks with an LLM-as-judge, on AWS SageMaker + Bedrock.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:52:03+00:00

### Short excerpt (up to 300 words)

> **Local environment** **Python 3.11**

### README headings

- ZenithStays LLM Fine-Tuning & MLOps Lab
- Table of Contents
- What you'll build
- Phase notebooks (run in order)
- Prerequisites
- Quickstart
- 1. Environment
- 2. AWS — this lab defaults to the `llm` profile (account <ACCOUNT_ID>).
- Make sure it's configured:
- 3. (only for notebook 03) a SageMaker execution role + GPU instance type.
- Must be a role SageMaker can assume — NOT your IAM user role.
- 4. Launch
- open 00_setup.ipynb and run top to bottom, then 02 → 03 → 04 → 05
- Configuration
- Hard rules — do not change unless you know exactly why
- Tunable — safe to adjust per run
- Scope
- Project layout
- Editing notebooks
- Honesty rules
- Cleanup
- delete lab data (does NOT touch shared endpoints)
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Prerequisites

> **Local environment** **Python 3.11**

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 65,148 |
| Jupyter Notebook | 46,242 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: boto3, botocore, huggingface-hub, jupyterlab, matplotlib, numpy, pandas, pyyaml, sagemaker

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 2
- Forks at capture: 5
- Last updated: 2026-09-14T17:59:15Z
- Last pushed: 2026-06-21T15:50:34Z
- Topics: amazon-bedrock, amazon-sagemaker, boto3, claude, fine-tuning, generative-ai, jupyter-notebook, llm, llm-evaluation, mlops, qlora, qwen

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-industryllm-mlops)
- [README](https://github.com/aws-samples/sample-industryllm-mlops/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-industryllm-mlops/issues)
- [Releases](https://github.com/aws-samples/sample-industryllm-mlops/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
