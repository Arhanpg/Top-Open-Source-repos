# GoogleCloudPlatform/alloydb-plugin

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/alloydb-plugin
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-08T07:56:55+00:00

## Project purpose

> [!NOTE] > Currently in beta (pre-v1.0), and may see breaking changes until the first stable release (v1.0).

## Why this project is used

Skills for AlloyDB

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: PLpgSQL, Python, HCL, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: PyYAML, cloudpickle, google-adk, google-auth, google-cloud-aiplatform, google-genai, httpx2, matplotlib, mcp, psycopg, pydantic, requests, starlette, uvicorn
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: skills/alloydb-agent-mode-quickstart/assets/agent_workspace/service/server.py, evals/alloydb-agent-mode-quickstart/setup.sh, evals/alloydb-agent-mode-quickstart/teardown.sh, evals/substitute_env.py

## Setup and usage

- Installation & Usage: To start interacting with your database, install the extension for your preferred AI agent, then launch the agent and use natural language to ask questions or perform tasks.
- Installation & Usage: For the latest version, check the [releases page][releases].
- Installation & Usage: [releases]: https://github.com/GoogleCloudPlatform/alloydb-plugin/releases
- Installation & Usage: You can use either of these two agents for Antigravity:
- Installation & Usage: - Antigravity CLI version **v1.6.0** or higher
- Installation & Usage: - Antigravity 2.0 version **v2.0.0** or higher.
- Installation & Usage: 💡 Tip — Migrating from Gemini CLI?
- Installation & Usage: If you previously installed this extension with gemini extensions install , you can convert it to an Antigravity plugin instead of reinstalling from scratch:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/alloydb-plugin/blob/main/README.md
- README SHA: cfde9cf1a53b174934cc75a6f8084214b0646f15
- Manifests: skills/alloydb-agent-mode-quickstart/scripts/requirements.txt, skills/alloydb-agent-mode-quickstart/assets/agent_workspace/service/Dockerfile, skills/alloydb-agent-mode-quickstart/assets/agent_workspace/service/requirements.txt
- Sampled source files: skills/alloydb-agent-mode-quickstart/assets/agent_workspace/service/server.py, evals/alloydb-agent-mode-quickstart/setup.sh, evals/alloydb-agent-mode-quickstart/teardown.sh, evals/substitute_env.py
- Git tree state: captured
- Evidence fingerprint: 03be07299630e1d3632696a68b372e4a1228c7488de8160238d4edb9b0039bed

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
