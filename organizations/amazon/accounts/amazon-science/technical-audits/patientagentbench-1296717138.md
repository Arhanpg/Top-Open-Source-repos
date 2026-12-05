# amazon-science/PatientAgentBench

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/PatientAgentBench
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T02:03:50+00:00

## Project purpose

This repository hosts the reference implementation for the paper > **PatientAgentBench: A Benchmark Framework for Evaluating Patient-Facing Health AI Agents**

## Why this project is used

PatientAgentBench: A Benchmark Framework for Evaluating Patient-Facing Health AI Agents

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: PyYAML, annotated-types, anthropic, anyio, boto3, botocore, certifi, charset-normalizer, contourpy, cycler, distro, fonttools, h11, httpcore, httpx, idna, jiter, jmespath, jsonpatch, jsonpointer, kiwisolver, langchain, langchain-anthropic, langchain-aws, langchain-core, langchain-openai, langchain-protocol, langgraph, langgraph-checkpoint, langgraph-prebuilt, langgraph-sdk, langsmith, matplotlib, numpy, openai, orjson, ormsgpack, packaging, pandas, pillow, pydantic, pydantic_core, pyparsing, python-dateutil, python-dotenv, regex, requests, requests-toolbelt, s3transfer, seaborn, six, sniffio, tenacity, tiktoken, tqdm, typing-inspection, typing_extensions, urllib3, uuid_utils, websockets, xxhash, zstandard
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/patient_agent_bench/__init__.py, src/patient_agent_bench/analyzer/__init__.py, src/patient_agent_bench/analyzer/generator.py, src/patient_agent_bench/analyzer/prompts.py

## Setup and usage

- Installation: PatientAgentBench targets Python 3.11+. Clone the repository, then use a virtual
- Installation: git clone https://github.com/amazon-science/PatientAgentBench.git
- Installation: source .venv/bin/activate # Windows: .venv\Scripts\activate
- Installation: pip install -e . # runtime install
- Installation: pip install -e ".[dev]" # with test/lint/type-check tooling
- Installation: Dependencies are declared in pyproject.toml; the commands above install
- Installation: everything needed. For exact reproducibility, requirements.txt pins the
- Installation: specific versions used during development — install it with

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-science/PatientAgentBench/blob/main/README.md
- README SHA: e782ea723d20edad5eee0a535554da9d3b751ea1
- Manifests: pyproject.toml, requirements.txt
- Sampled source files: src/patient_agent_bench/__init__.py, src/patient_agent_bench/analyzer/__init__.py, src/patient_agent_bench/analyzer/generator.py, src/patient_agent_bench/analyzer/prompts.py
- Git tree state: captured
- Evidence fingerprint: 076798d561a92dffc17d26157e8fef2c37125bca7960961b712b1292561957ce

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
