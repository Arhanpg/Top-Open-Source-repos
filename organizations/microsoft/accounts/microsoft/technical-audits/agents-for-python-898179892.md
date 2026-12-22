# microsoft/Agents-for-python

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/Agents-for-python
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T09:18:45+00:00

## Project purpose

The Microsoft 365 Agent SDK simplifies building full stack, multichannel, trusted agents for platforms including M365, Teams, Copilot Studio, and Webchat. We also offer integrations with 3rd parties such as Facebook Messenger, Slack, or Twilio. The SDK provides developers with the building blocks to create agents that handle user interactions, orchestrate requests, reason responses, and collaborate with other agents.

## Why this project is used

This repository is for active development of the Microsoft 365 Agent SDK components for Python

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, HTML, PowerShell, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: aiohttp, click, microsoft-agents-activity, microsoft-agents-authentication-msal, microsoft-agents-hosting-aiohttp, microsoft-agents-hosting-core, microsoft-agents-hosting-dialogs, microsoft-agents-hosting-fastapi, microsoft-agents-hosting-testing, microsoft-agents-testing, psutil, pydantic, pytest, pytest-aiohttp, pytest-asyncio, pytest-mock, python-dotenv, requests
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: dev/microsoft-agents-hosting-testing/microsoft_agents/hosting/testing/presets/basic/my_agent/src/main.py, test_samples/agentic-test/src/main.py, test_samples/compat/dialogs/complex_dialog/src/main.py, test_samples/compat/dialogs/custom_dialogs/src/main.py

## Setup and usage

- Getting Started: The best way to get started with these packages is to look at the samples available in https://github.com/microsoft/Agents

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/Agents-for-python/blob/main/README.md
- README SHA: 771badcc364922b28c8c427d7964b93b3b5987b9
- Manifests: versioning/pyproject.toml, dev/integration/pyproject.toml, dev/microsoft-agents-hosting-testing/pyproject.toml, libraries/microsoft-agents-activity/pyproject.toml, libraries/microsoft-agents-activity/setup.py, libraries/microsoft-agents-authentication-entra-auth-sidecar/pyproject.toml
- Sampled source files: dev/microsoft-agents-hosting-testing/microsoft_agents/hosting/testing/presets/basic/my_agent/src/main.py, test_samples/agentic-test/src/main.py, test_samples/compat/dialogs/complex_dialog/src/main.py, test_samples/compat/dialogs/custom_dialogs/src/main.py
- Git tree state: captured
- Evidence fingerprint: fa8275a1c9dd2575b0dd2f4b6337ab2338a0e037c9a4c9fefad584fa762bce2b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
