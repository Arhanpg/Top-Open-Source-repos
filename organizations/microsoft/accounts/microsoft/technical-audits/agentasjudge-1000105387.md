# microsoft/AgentAsJudge

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/AgentAsJudge
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T03:01:23+00:00

## Project purpose

This project evaluates the agentic quality of text samples using a multi-agent reasoning pipeline. It leverages Azure OpenAI services and a set of predefined prompts to assess the quality of content on a scale of 1 to 5, providing constructive feedback and scoring.

## Why this project is used

An agentic evaluation framework

## Core features

- **Multi-Agent Evaluation**: Includes discussion, criticism, and ranking agents to evaluate text samples.: **Multi-Agent Evaluation**: Includes discussion, criticism, and ranking agents to evaluate text samples.
  - Evidence: README.md#Features Offered
- **Customizable Prompts**: Prompts for agents can be tailored to specific evaluation needs.: **Customizable Prompts**: Prompts for agents can be tailored to specific evaluation needs.
  - Evidence: README.md#Features Offered
- **Scoring and Feedback**: Provides a score (1–10) and detailed feedback for each sample.: **Scoring and Feedback**: Provides a score (1–10) and detailed feedback for each sample.
  - Evidence: README.md#Features Offered
- **Azure Integration**: Utilizes Azure OpenAI services for model inference.: **Azure Integration**: Utilizes Azure OpenAI services for model inference.
  - Evidence: README.md#Features Offered

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: PyJWT, annotated-types, anyio, autogen-agentchat, autogen-core, autogen-ext, azure-core, azure-identity, certifi, cffi, charset-normalizer, colorama, cryptography, distro, h11, httpcore, httpx, idna, importlib_metadata, jiter, jsonref, load-dotenv, msal, msal-extensions, openai, opentelemetry-api, pillow, protobuf, pycparser, pydantic, pydantic_core, python-dotenv, regex, requests, six, sniffio, tiktoken, tqdm, typing-inspection, typing_extensions, urllib3, zipp
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.py, agent_llm_evaluation/agent_llm_evaluation/inner_monologue.py, agent_llm_evaluation/agent_llm_evaluation/monologue_qulaity_metric.py, agent_llm_evaluation/agent_llm_evaluation/plot_results.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/AgentAsJudge/blob/main/README.md
- README SHA: 551a7f295b008d63ab4c324cf528bc6901195913
- Manifests: requirements.txt
- Sampled source files: main.py, agent_llm_evaluation/agent_llm_evaluation/inner_monologue.py, agent_llm_evaluation/agent_llm_evaluation/monologue_qulaity_metric.py, agent_llm_evaluation/agent_llm_evaluation/plot_results.py
- Git tree state: captured
- Evidence fingerprint: 589de1be567d1b0a876feb2b4e55dc58c686741a04a343c824816508296c36fd

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
