# industrial-edge/pingpong-csharp

- Company: Siemens
- Account: industrial-edge
- Repository: https://github.com/industrial-edge/pingpong-csharp
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-03T14:33:35+00:00

## Project purpose

This application example contains the source files to build a Databus Ping Pong application implemented in C#.

## Why this project is used

C# implementation of the Databus Ping Pong example

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/PingPong.cs

## Setup and usage

- Installation: Please refer to the Installation section on how to build and deploy the application to an IED:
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

- README: https://github.com/industrial-edge/pingpong-csharp/blob/main/README.md
- README SHA: e6078d65d35d49ae3fb3f8930c443094bbeb07a5
- Manifests: none
- Sampled source files: src/PingPong.cs
- Git tree state: captured
- Evidence fingerprint: 4b094047e8020e6c3718980b078b69f3a48a24a5bdaa983688ff128ff43b4b92

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
