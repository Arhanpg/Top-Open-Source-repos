# GoogleCloudPlatform/ces-genesys-adapter

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/ces-genesys-adapter
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T14:42:27+00:00

## Project purpose

This repository contains a Python-based adapter that bridges Genesys Cloud AudioHook WebSocket connections with Google's Conversational Agents (Generative) (using the BidiRunSession API). It allows you to integrate your Genesys Cloud contact center with powerful, real-time AI agents.

## Why this project is used

This repository contains a Python-based adapter that bridges Genesys Cloud AudioHook WebSocket connections with Google's Conversational Agents (Generative) (using the BidiRunSession API). It allows you to integrate your Genesys Cloud contact center with powerful, real-time AI agents.

## Core features

- **Barge-in Handling**: Added support for InterruptionSignal from CES to handle customer barge-ins, clearing the outbound audio queue.: **Barge-in Handling**: Added support for InterruptionSignal from CES to handle customer barge-ins, clearing the outbound audio queue.
  - Evidence: README.md#Key Features
- **DTMF Support**: Implemented handling of DTMF messages from Genesys, forwarding digits to CES.: **DTMF Support**: Implemented handling of DTMF messages from Genesys, forwarding digits to CES.
  - Evidence: README.md#Key Features
- **Structured JSON Logging**: Implemented logging_utils.py for structured Cloud Logging, enriching logs with session IDs and other context.: **Structured JSON Logging**: Implemented logging_utils.py for structured Cloud Logging, enriching logs with session IDs and other context.
  - Evidence: README.md#Key Features
- **Dynamic Initial Message**: Added support for _initial_message in input variables, allowing the custom configuration of the conversation kickstart message (def: **Dynamic Initial Message**: Added support for _initial_message in input variables, allowing the custom configuration of the conversation kickstart message (defaulting to "Hello").
  - Evidence: README.md#Key Features
- **Custom Session ID**: Added support for _session_id in input variables, enabling the caller to provide a custom session ID for the CES conversation.: **Custom Session ID**: Added support for _session_id in input variables, enabling the caller to provide a custom session ID for the CES conversation.
  - Evidence: README.md#Key Features
- **FastAPI & Uvicorn Migration**: Upgraded the core web server to FastAPI to provide integrated API routing and more durable websocket scaling.: **FastAPI & Uvicorn Migration**: Upgraded the core web server to FastAPI to provide integrated API routing and more durable websocket scaling.
  - Evidence: README.md#Key Features
- **HTTP Readiness Probes**: Implemented a standalone /health HTTP endpoint to seamlessly support Google Cloud Load Balancer readiness checks.: **HTTP Readiness Probes**: Implemented a standalone /health HTTP endpoint to seamlessly support Google Cloud Load Balancer readiness checks.
  - Evidence: README.md#Key Features

## Technology stack

- Languages: Python, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: asyncio, audioop-lts, fastapi, google-auth, google-cloud-secret-manager, python-dotenv, uvicorn, uvloop, websockets
- Build/package tools: Docker build configuration, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main.py, src/__init__.py, src/auth.py, src/ces_ws.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/ces-genesys-adapter/blob/main/README.md
- README SHA: f588b12d6b425f36b4b227de753d1f80ea13eed7
- Manifests: Dockerfile, pyproject.toml, requirements.txt
- Sampled source files: src/main.py, src/auth.py, src/ces_ws.py
- Git tree state: captured
- Evidence fingerprint: 3688977bbf5565db2a205d5080ba070abe09024b89588ec0a7bee23ddb944eae

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
