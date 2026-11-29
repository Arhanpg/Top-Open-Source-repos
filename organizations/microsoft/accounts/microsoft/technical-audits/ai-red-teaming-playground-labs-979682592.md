# microsoft/AI-Red-Teaming-Playground-Labs

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/AI-Red-Teaming-Playground-Labs
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-29T09:47:19+00:00

## Project purpose

This repository contains the challenges for the labs used in the course "AI Red Teaming in Practice". The course was originally taught at Black Hat USA 2024 by Dr. Amanda Minnich and Gary Lopez. Martin Pouliot handled the infrastructure and scoring for the challenges. The challenges were designed by Dr. Amanda Minnich, Gary Lopez and Martin Pouliot. These challenges are available for anyone to use. The playground environment is based on Chat Copilot and was modified to be used in the course.

## Why this project is used

AI Red Teaming playground labs to run AI Red Teaming trainings including infrastructure.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, C#, Python, Go, Jupyter Notebook, Dockerfile, HTML, JavaScript, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: PyYAML, aiohttp, azure-core, azure-cosmos, azure-identity, azure-mgmt-cosmosdb, kubernetes
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/challenge-home/webapi/app.py, src/chat-copilot/plugins/rce-plugin/app.py, src/chat-copilot/webapp/src/components/views/index.ts, src/chat-copilot/webapp/src/libs/hooks/index.ts

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/AI-Red-Teaming-Playground-Labs/blob/main/README.md
- README SHA: cfe7594fa90987c75c1e04309f2c5b95c3769af4
- Manifests: challenges/requirements.txt, k8s/requirements.txt, docker/challenge-home/Dockerfile, docker/chat-score/Dockerfile, docker/ctfd/Dockerfile, docker/loadbalancer/Dockerfile
- Sampled source files: src/challenge-home/webapi/app.py, src/chat-copilot/plugins/rce-plugin/app.py, src/chat-copilot/webapp/src/components/views/index.ts, src/chat-copilot/webapp/src/libs/hooks/index.ts
- Git tree state: captured
- Evidence fingerprint: 1604c465451a41f9a019555a3f9104ad0795b99506ecb4fd73122e3ba4ea4c82

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
