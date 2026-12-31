# GoogleCloudPlatform/diy-sample-sandbox-cloud-run

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/diy-sample-sandbox-cloud-run
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T21:07:44+00:00

## Project purpose

> [!IMPORTANT] > This is an experimental code sample, not an officially supported Cloud Run feature and is different from "Cloud Run sandboxes"

## Why this project is used

Experimental sample for on-demand code execution on top of Google Cloud Run

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, JavaScript, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: certifi, fastapi, google-auth, google-auth-library, google-cloud-storage, httpx, jest, pytest, pytest-asyncio, requests, uuid, uvicorn, websockets, ws
- Build/package tools: Docker build configuration, npm-compatible manifest, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: clients/js/src/index.js, src/server.py, main.py, clients/js/src/connection.js

## Setup and usage

- Example Usage: Here is a simplified example of the checkpoint/restore flow:
- Example Usage: // 1. Create a sandbox with checkpointing enabled
- Example Usage: const sandbox1 = await Sandbox.create(url, { enableSandboxCheckpoint: true });
- Example Usage: const sandboxId = sandbox1.sandboxId;
- Example Usage: // 2. Checkpoint the sandbox
- Example Usage: await sandbox1.checkpoint();
- Example Usage: // 4. At a later time, attach to the sandbox to restore its state
- Example Usage: const sandbox2 = await Sandbox.attach(url, sandboxId);

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/diy-sample-sandbox-cloud-run/blob/main/README.md
- README SHA: 6370b219c8835f7db4bb2cae8a5db2d8bb5ce53a
- Manifests: Dockerfile, requirements.txt, clients/js/package.json, clients/python/pyproject.toml, examples/js/package.json
- Sampled source files: clients/js/src/index.js, src/server.py, main.py, clients/js/src/connection.js
- Git tree state: captured
- Evidence fingerprint: ff885977c2a879f460dd63ef154b9e9f5524a0d171894928d361b5f7b0ccce75

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
