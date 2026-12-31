# microsoft/Build26-DEM310-ship-code-faster-with-ai-powered-nosql-schema-design

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/Build26-DEM310-ship-code-faster-with-ai-powered-nosql-schema-design
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T09:42:09+00:00

## Project purpose

NoSQL schema design is hard—denormalization decisions, partition key selection, and data modeling patterns require expertise. Use GitHub Copilot and the new Azure Cosmos DB Agent Kit to accelerate development with AI-assisted schema generation, query optimization suggestions, and refactoring recommendations. Iterate rapidly with the new Mac/Linux emulator for local testing. Demo shows schema evolution across three iterations in 30 minutes versus days of manual design.

## Why this project is used

Demo showing AI-assisted NoSQL schema design using GitHub Copilot and Azure Cosmos DB Agent Kit — schema generation, query optimization, and rapid iteration with the local emulator. From Microsoft Build 2026.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, JavaScript, Bicep, TSQL, PowerShell
- Frameworks/libraries: Unknown / not established
- Dependency names: azure-cosmos, azure-identity, openai, pydantic, python-dotenv
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/iteration-02-optimized/complete/app/main.py, src/iteration-02-optimized/demo/app/main.py, demo/app/__init__.py, src/iteration-01-naive/naive-a/demo-shell/01-setup.cosmos.js

## Setup and usage

- 🚀 Getting started: If you'd like to follow along with this demo at your own pace:
- 🚀 Getting started: 1. **Clone this repository**
- 🚀 Getting started: git clone https://github.com/microsoft/Build26-DEM310.git
- 🚀 Getting started: 2. **Install the Azure Cosmos DB emulator (local, free)**
- 🚀 Getting started: - Recommended: install the **classic Azure Cosmos DB Emulator** for Windows from Install and develop locally with the Azure Cosmos DB Emulator. It reports differentiated, production-like RU charges, which is what makes the iteration-to-iteration comparison in this demo land.
- 🚀 Getting started: - Cross-platform alternative (preview): the Linux Docker emulator (mcr.microsoft.com/cosmosdb/linux/azure-cosmos-emulator:vnext-preview) runs on Windows, macOS, and Linux — useful for connectivity, but it currently returns a flat synthetic RU per request, so prefer the classic emulator when comparing iterations.
- 🚀 Getting started: - **Validate:** start the emulator container and confirm the Data Explorer loads at https://localhost:8081/_explorer/index.html.
- 🚀 Getting started: 3. **Install the Azure Cosmos DB extension for Visual Studio Code (preferred path for the Agent Kit and Shell)**

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/Build26-DEM310-ship-code-faster-with-ai-powered-nosql-schema-design/blob/main/README.md
- README SHA: 0fda92ef5537e99018f6a3e93f146254e008c408
- Manifests: src/requirements.txt, src/iteration-04-hybrid-vector-search/requirements.txt
- Sampled source files: src/iteration-02-optimized/complete/app/main.py, src/iteration-02-optimized/demo/app/main.py, demo/app/__init__.py, src/iteration-01-naive/naive-a/demo-shell/01-setup.cosmos.js
- Git tree state: captured
- Evidence fingerprint: 8f0c6fbeb0595eb910498516ed9287a983dbaeae92c2a48af5b53444cf37f3c9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
