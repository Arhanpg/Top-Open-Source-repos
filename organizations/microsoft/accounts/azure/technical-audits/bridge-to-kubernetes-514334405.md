# Azure/Bridge-To-Kubernetes

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/Bridge-To-Kubernetes
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T18:53:57+00:00

## Project purpose

Welcome to Bridge-To-Kubernetes! Bridge to Kubernetes extends the Kubernetes perimeter to your development computer allowing you to write, test, and debug microservice code while connected to your Kubernetes cluster with the rest of your application or services. You can simply run your code natively on your development workstation while connected to the Kubernetes cluster, allowing you to test your code changes in the context of the larger application.

## Why this project is used

Bridge To Kubernetes (B2K) is development tool to debug microservices, pods which redirects traffic to your local development machine and vice versa.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, Shell, PowerShell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/common.tests/ClientConfigTests.cs, src/common.tests/ConsoleOutputTests.cs, src/common.tests/EnumExtensionsTest.cs, src/common.tests/Extensions/DateTimeExtensionsTests.cs

## Setup and usage

- CLI tool installation: - curl -fsSL https://raw.githubusercontent.com/Azure/Bridge-To-Kubernetes/main/scripts/install.sh | bash
- CLI tool installation: - Supports Linux, Darwin, Windows - use WSL (installation link here) or Git Bash (installation link here)

## Limitations and caveats

- Security Reporting Guidance: Checkout the SECURITY.md file in this repo for details.

## Evidence and provenance

- README: https://github.com/Azure/Bridge-To-Kubernetes/blob/main/README.md
- README SHA: 05538a5e206a81f11d9915ebd24eae6888f430fa
- Manifests: src/devhostagent.restorationjob/Dockerfile, src/devhostagent/Dockerfile, src/LocalAgent/Dockerfile, src/routingmanager/Dockerfile
- Sampled source files: src/common.tests/ClientConfigTests.cs, src/common.tests/ConsoleOutputTests.cs, src/common.tests/EnumExtensionsTest.cs, src/common.tests/Extensions/DateTimeExtensionsTests.cs
- Git tree state: captured
- Evidence fingerprint: 28f509c0479113df635d21188d838aeb836ac0af04709585e89b577f0051b8c2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
