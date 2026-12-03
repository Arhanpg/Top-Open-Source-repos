# industrial-edge/pingpong-python

- Company: Siemens
- Account: industrial-edge
- Repository: https://github.com/industrial-edge/pingpong-python
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-03T14:41:35+00:00

## Project purpose

Application example how to communicate over MQTT broker (called Databus in case of Industrial Edge) using Flow Creator and Python.

## Why this project is used

Industrial Edge application example to show how to play ping pong using MQTT and system applications

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HTML, Python, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: paho-mqtt
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main.py

## Setup and usage

- QuickStart: If you want to run everything locally with single command just run docker-compose up -d and open webpage on localhost:1880 and import flows.
- Installation: Please refer to the Installation section of the *Ping Pong in C#* repository on how to build and deploy the application to an IED. Just use the source files from this repository and follow the instructions.
- Installation: - Configuring the Industrial Edge Databus
- Installation: - Create configuration for the application
- Installation: - Upload the application to the Industrial Edge Management
- Installation: - Configuring and deploying the application to a Industrial Edge Device
- Complete Installation: Comprehensive instructions for building and installing this application is available in the Installation guide.
- Usage: Once the application is successfully deployed to the IED, it can be tested using the Flow Creator.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/industrial-edge/pingpong-python/blob/main/README.md
- README SHA: b0b1520d73dcc91240f293648c651ab3d11ffbe1
- Manifests: src/Dockerfile, src/requirements.txt
- Sampled source files: src/main.py
- Git tree state: captured
- Evidence fingerprint: 0406c34c565e436789e4d06de0f9b1686faa9f4c01f2977a204c09e3bb884a1b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
