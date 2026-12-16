# Tencent/TokenHub-Vendor-Verifier

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/TokenHub-Vendor-Verifier
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-16T22:00:31+00:00

## Project purpose

对大模型供应商做**性能压测**与**效果评测**的一体化验证工具集。性能压测支持 OpenAI / Anthropic 双协议端点，效果评测支持任意 OpenAI 兼容端点，跑完自动产出报告与结构化产物。

## Why this project is used

对大模型供应商做**性能压测**与**效果评测**的一体化验证工具集。性能压测支持 OpenAI / Anthropic 双协议端点，效果评测支持任意 OpenAI 兼容端点，跑完自动产出报告与结构化产物。

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: PyYAML, aiohttp, evalscope, jsonlines, jsonschema, litellm, loguru, modelscope, modelscope-hub, nltk, openai, openpyxl, pyarrow, pycocoevalcap, pycocotools, pydantic-settings, python-dotenv, requests, rich, sseclient, tabulate, tenacity, termcolor, tiktoken, tqdm, transformers, typer
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: thvv/cli.py, thvv/__init__.py, thvv/eval/run.sh, thvv/eval/scripts/cache_stats.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Tencent/TokenHub-Vendor-Verifier/blob/main/README.md
- README SHA: 618f1e2be31e5e1fe242e844f7fdba89f8f21f7b
- Manifests: thvv/eval/requirements.txt, thvv/perf/requirements.txt
- Sampled source files: thvv/cli.py, thvv/__init__.py, thvv/eval/run.sh, thvv/eval/scripts/cache_stats.py
- Git tree state: captured
- Evidence fingerprint: c92ecf52beda740f7f83802af1280e915a0e9c6dafbe3314f8cef0bd289dfa44

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
