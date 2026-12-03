# industrial-edge/pingpong-nodejs

- Company: Siemens
- Account: industrial-edge
- Repository: https://github.com/industrial-edge/pingpong-nodejs
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-03T14:37:35+00:00

## Project purpose

This application example contains the source files to build a Databus Ping Pong application implemented in Node.js.

## Why this project is used

Javascript implementation of the Databus Ping Pong example

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: mqtt, paho-mqtt
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/server.js

## Setup and usage

- Installation: Please refer to the Installation section of the *Ping Pong in C#* repository on how to build and deploy the application to an IED. Just use the source files from this repository and follow the instructions.
- Installation: - Configuring the Industrial Edge Databus
- Installation: - Create configuration for the application
- Installation: - Upload the application to the Industrial Edge Management
- Installation: - Configuring and deploying the application to a Industrial Edge Device
- Usage: Once the application is successfully deployed to the IED, it can be tested using the Flow Creator.
- Usage: On the IED restart the PingPong application, to ensure the right configuration is used. Then open the app Flow Creator and set it up as following:
- Usage: - Connect an "inject" node with a "mqtt out" node

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/industrial-edge/pingpong-nodejs/blob/main/README.md
- README SHA: 28f4c93017adb9e95bac51c1f27269106812018a
- Manifests: src/package.json
- Sampled source files: src/server.js
- Git tree state: captured
- Evidence fingerprint: 14f35cad729e3621c38b8d8acd42370214f28b2f00baf4819ed7e3a1f2df3c76

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
