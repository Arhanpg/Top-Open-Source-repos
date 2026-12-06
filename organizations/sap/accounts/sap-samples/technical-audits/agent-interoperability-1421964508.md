# SAP-samples/agent-interoperability

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/agent-interoperability
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T14:51:24+00:00

## Project purpose

-->

## Why this project is used

Implementation and configuration guides with sample code for connecting third-party AI platforms — Amazon Quick, Microsoft Copilot, and Google Gemini Enterprise - to agents on the SAP Business AI Platform via the A2A protocol and SAP Agent Gateway.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, C#, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: PyJWT, a2a-sdk, aiohttp, boto3, gcsfs, google-adk, google-api-python-client, google-cloud-agentplatform, google-cloud-aiplatform, google-cloud-logging, mcp, opentelemetry-resourcedetector-gcp, protobuf, uvicorn
- Build/package tools: Docker build configuration, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: 02-gcp-integration/code/gcp-agent-bridge/app/__init__.py, 02-gcp-integration/code/gcp-agent-bridge/app/agent.py, 02-gcp-integration/code/gcp-agent-bridge/app/app_utils/a2a.py, 02-gcp-integration/code/gcp-agent-bridge/app/app_utils/reasoning_engine_adapter.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Known Issues: See the detailed cookbook for known issues.

## Evidence and provenance

- README: https://github.com/SAP-samples/agent-interoperability/blob/main/README.md
- README SHA: 9d1357fadc05ad6856c6cea0f8f1a20ba3da467f
- Manifests: 01-aws-integration/code/requirements.txt, 02-gcp-integration/code/gcp-agent-bridge/Dockerfile, 02-gcp-integration/code/gcp-agent-bridge/pyproject.toml
- Sampled source files: 02-gcp-integration/code/gcp-agent-bridge/app/__init__.py, 02-gcp-integration/code/gcp-agent-bridge/app/agent.py, 02-gcp-integration/code/gcp-agent-bridge/app/app_utils/a2a.py, 02-gcp-integration/code/gcp-agent-bridge/app/app_utils/reasoning_engine_adapter.py
- Git tree state: captured
- Evidence fingerprint: 4a7acf38d9f061b635d9679e30dd13bd1b158a94facd4d9ce6c2b8f5ce9ce362

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
