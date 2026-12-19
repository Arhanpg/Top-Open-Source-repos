# SAP/mirrorbench

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/mirrorbench
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:31:44+00:00

## Project purpose

MirrorBench is an automatic, extensible Framework to Evaluate User-Proxy Agents for Human-Likeness. It provides a modular architecture to benchmark different User-Proxy Agents against a variety of realism metrics. MirrorBench is designed to be extensible, allowing researchers and developers to bring their own agents and metrics into the framework.

## Why this project is used

[KDD 2026] An automatic, extensible Framework to Evaluate User-Proxy Agents for Human-Likeness. 🌟 Star if you like it!

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python, Makefile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: datasets, langchain-openai, nltk, openai, platformdirs, pydantic, python-dotenv, pyyaml, rich, structlog, tenacity, tiktoken
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: mirrorbench/cli.py, mirrorbench/core/config.py, mirrorbench/core/constants.py, mirrorbench/core/env.py

## Setup and usage

- Quick Start: To get started with benchmarking your User-Proxy Agents, you can either use the code or CLI.
- Quick Start: In order to run a benchmark, you need to define a job configuration in a YAML file. Below is an example of a simple job configuration:
- LLM Usage: To use LLMs or any external API services, you will most likely need to set up and use API keys or authentication tokens. The package by default accesses environment variables addedn in .env file in your working directory. Alternatively, you can set the environment variables directly in your system using the following code snippet:
- LLM Usage: os.environ["OPENAI_API_KEY"] = "your_openai_api_key"
- LLM Usage: The package has built-in support for Langchain based LLM clients. In case you would like to support other LLM clients, you can implement and register a custom LLM wrapper as shown for LangChainChatClient.

## Limitations and caveats

- Security / Disclosure: If you find any bug that may be a security problem, please follow our instructions at in our security policy on how to report it. Please do not create GitHub issues for security-related doubts or problems.

## Evidence and provenance

- README: https://github.com/SAP/mirrorbench/blob/main/README.md
- README SHA: f43f5f8de41055e00c040b8a9f58f8b3a14d0fbb
- Manifests: Makefile, pyproject.toml
- Sampled source files: mirrorbench/cli.py, mirrorbench/core/config.py, mirrorbench/core/constants.py, mirrorbench/core/env.py
- Git tree state: captured
- Evidence fingerprint: 64a376a0b1bcf69447b2b160ed685bac85d73ed00a8a3c4a9df19ffe8cdb1d36

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
