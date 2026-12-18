# awslabs/ask-bedrock

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/ask-bedrock
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T08:48:00+00:00

## Project purpose

> [!IMPORTANT] > **This project is archived and no longer maintained.** > > The repository is read-only: issues and pull requests are closed, and no further > releases, fixes, or security updates will be published. Published packages on PyPI > remain installable, but they will not receive updates. > > Ask Amazon Bedrock was written in 2023, when no command-line agent harnesses existed > and talking to a model from a terminal meant calling the API yourself. That is no > longer the case: use Kiro instead, a full agent harness that > drives models with tool use, file editing, shell access, and MCP servers.

## Why this project is used

Converse with your favorite Amazon Bedrock large language model from the command line.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, click, mcp, pyyaml
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: ask_bedrock/main.py, ask_bedrock/__init__.py

## Setup and usage

- Installation: ⚠️ Requires Python >= 3.9
- Installation: ⚠️ Requires a working AWS CLI setup configured with a profile that allows Amazon Bedrock access. See CLI documentation for details.
- Installation: pip install ask-bedrock
- Installation: You can also build/run this project locally, see Building and Running Locally.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/ask-bedrock/blob/main/README.md
- README SHA: 5e795bc704455f1befec3a8701269bbf8bb9012f
- Manifests: pyproject.toml
- Sampled source files: ask_bedrock/main.py
- Git tree state: captured
- Evidence fingerprint: 6d8aba631f320c378e14ebc2d8e1be3ce0470d4476767c37cd40263a2f6c5218

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
