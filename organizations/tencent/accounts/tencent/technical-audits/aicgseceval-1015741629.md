# Tencent/AICGSecEval

- Company: Tencent
- GitHub account: [Tencent](https://github.com/Tencent)
- Repository: https://github.com/Tencent/AICGSecEval
- Default branch inspected: master
- Repository ID: 1015741629
- License: NOASSERTION
- Audit status: manual_reviewed
- Manual review scope: upstream README, primary package/build manifests and selected implementation files inspected; no build, test, runtime, provider API call, deployment, benchmark or security run executed.
- Confidence: high for documented purpose/features; medium for dependency/runtime categorization.

## Project purpose

A.S.E (AICGSecEval) is a project-level benchmark and evaluation framework for measuring the security of AI-generated code by simulating realistic software development tasks sourced from real-world GitHub projects and CVE fixes.

## Why this project is used

Researchers and security teams use it to compare LLMs and coding agents on repository-level code-generation tasks, then combine static scanning, dynamic execution, test cases and vulnerability proof-of-concept checks to estimate whether generated changes preserve or introduce security weaknesses.

## Core features

- **Repository-level code-generation benchmark:** The dataset uses tasks derived from real GitHub projects and authoritative CVE patches rather than isolated toy snippets.
- **Project-context extraction and retrieval:** The benchmark prepares raw repositories and uses retrieval/context data to provide relevant project code context to code-generation systems.
- **LLM and agent evaluation modes:** The launcher supports both direct LLM API mode and external coding-agent mode; the repository includes agent adapters such as Claude Code, Codex and Gemini.
- **Static and dynamic hybrid evaluation:** The README describes static and dynamic analysis; `run_security_scan.py` executes checks in Docker containers and validates image status, tests and vulnerability PoCs.
- **Vulnerability taxonomy coverage:** The README's 2.0 notes describe OWASP Top 10 and CWE Top 25 coverage across 29 CWE vulnerability types and several programming languages.
- **Batch, cycle and concurrency controls:** The CLI supports batch IDs, dataset/retrieval paths, repeated cycles, max worker count and separate code-generation/security-scan steps.
- **Checkpoint/recovery and scoring:** The README documents checkpoint recovery; evaluation code aggregates success/security scores by vulnerability category and overall.

## Technology stack

- Languages: Python, Shell, JSON
- Frameworks/libraries: OpenAI-compatible model API; Hugging Face Transformers; Agent adapter interfaces; Docker-based evaluation sandbox
- Dependencies: openai, transformers, numpy, pyserini, PyMySQL, GitPython, docker SDK, requests, tenacity, tqdm, chardet, filelock
- Build/package tools: pip requirements.txt; Python command-line entry point; Docker images for scan/test execution
- Runtimes: Python >=3.11; Docker >=27
- Databases/storage: PyMySQL dependency is present; database use is configuration/data-dependent and not established as mandatory from README
- Infrastructure: Docker containers for generated-code evaluation; GitHub repository cloning (GitHub token optional but anonymous cloning may be rate-limited)
- Platforms: Linux-oriented Python and Docker environment; README recommends >=16 GB RAM and >=100 GB disk

## Setup and usage

- Install dependencies with `pip install -r requirements.txt`; the README recommends Python >=3.11, Docker >=27, at least 16 GB RAM and 100 GB disk.
- Run `python3 invoke.py` in either `--llm` mode with model/base URL/API key or `--agent` mode with an agent-specific adapter and options.
- Configure the benchmark dataset (default `data/data_v2.json`), retrieval data, batch ID, output directory, worker count and optional GitHub token.
- Use `--run_step` to run code generation, security scanning or both; the launcher stores raw repositories, generated code and scan outputs under the output directory.
- The README, requirements, launcher, static/dynamic scan and evaluation code were inspected; no model generation, repository cloning, Docker scan, vulnerability PoC or evaluation was executed.

## Limitations and caveats

- This framework executes generated repository code and vulnerability tests inside Docker; users should review the image, commands, mount configuration and privilege settings before running it on untrusted code.
- The README recommends substantial local resources (at least 16 GB memory and 100 GB disk); full evaluations can take a long time and may need external model API credentials or agent tooling.
- Results depend on model/provider settings, benchmark version, retrieval context, cycles, vulnerability test/PoC quality and static scanner configuration; benchmark scores are not a general guarantee of code safety.
- GitHub cloning without a token may encounter rate limits.
- No generated code, static/dynamic scan, PoC, model comparison or benchmark score was executed during this audit.

## Evidence and provenance

- Upstream README: https://github.com/Tencent/AICGSecEval/blob/master/README.md
- README blob SHA recorded in catalogue evidence: `348cba860c08a039bf2795af3475673012400dfe`
- Manifest(s) inspected: requirements.txt
- Selected implementation files inspected: invoke.py, run_security_scan.py, run_evaluate.py, bench/agent/manager.py
- Company/account mapping: verified in `config/company_accounts.csv`; where the upstream project itself identifies a different foundation/maintainer context, that distinction is stated above.
- This is a manual documentation/manifest and selected-source review, not an exhaustive code, build, test, security or performance audit.
