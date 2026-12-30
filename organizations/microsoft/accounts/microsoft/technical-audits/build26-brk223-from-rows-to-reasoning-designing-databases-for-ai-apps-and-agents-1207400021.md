# microsoft/Build26-BRK223-from-rows-to-reasoning-designing-databases-for-ai-apps-and-agents

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/Build26-BRK223-from-rows-to-reasoning-designing-databases-for-ai-apps-and-agents
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T20:55:47+00:00

## Project purpose

AI applications and agents require data platforms designed for reasoning, not just transactions. Traditional architectures force developers to stitch data systems together, adding latency and complexity. In this demo-rich session, we'll show the latest innovations in **SQL Database** and **Azure Cosmos DB**, then build an app on **Azure HorizonDB**, Azure's new cloud-native PostgreSQL service, to show how AI apps built directly in the database simplify design and enable reasoning over operational data.

## Why this project is used

Demo-rich session resources covering SQL Database, Azure Cosmos DB, and Azure HorizonDB innovations for building AI apps that reason over operational data. From Microsoft Build 2026.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: PowerShell, TSQL, JavaScript, CSS, PLpgSQL, Python, HTML, Bicep, Shell, C#, Dockerfile, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: @vitejs/plugin-react, concurrently, cors, dotenv, express, fastapi, lucide-react, pg, python-dotenv, react, react-dom, react-markdown, remark-gfm, uvicorn, vite
- Build/package tools: Docker build configuration, npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/cosmosdb/Customer_Success_Agent/app.py, src/cosmosdb/Customer_Success_Agent/backend/app.py, src/horizondb/zava-designer-agent-ui-demo/server.js, src/cosmosdb/Customer_Success_Agent/backend/memory_service.py

## Setup and usage

- 🏫 Getting started in a guided session: To follow along in the room:
- 🏫 Getting started in a guided session: - Watch the SQL demo land its data-platform features against the overarching story (operational data → grounding → agent reasoning).
- 🏫 Getting started in a guided session: - Compare how Cosmos DB and HorizonDB pick up the same story with different data platform patterns.
- 🏫 Getting started in a guided session: - Grab the QR code on the closing slide to clone this repo and try the SQL demo at home today.
- 🏠 Getting started in your own environment: If you're following at your own pace, each demo has its own quick-start:
- 🏠 Getting started in your own environment: - **SQL:** src/sql/README.md — Windows 11 + Docker Desktop + .NET 10 + PowerShell 7. Cold build ~12–15 min.
- 🏠 Getting started in your own environment: - **Cosmos DB:** src/cosmosdb/README.md - Azure Cosmos DB for NoSQL + Micrsoft Foundry + Azure Durable Functions (optional).
- 🏠 Getting started in your own environment: - **HorizonDB:** src/horizondb/README.md — Azure HorizonDB + Node.js 18+ + product data loaded, then follow Quick Start to run the Zava Designer Agent.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/Build26-BRK223-from-rows-to-reasoning-designing-databases-for-ai-apps-and-agents/blob/main/README.md
- README SHA: dd5cad9439bd25943676b9fd219596176c68766c
- Manifests: src/cosmosdb/Customer_Success_Agent/Makefile, src/horizondb/zava-designer-agent-ui-demo/package.json, src/cosmosdb/Customer_Success_Agent/backend/requirements.txt, src/cosmosdb/Customer_Success_Agent/frontend/package.json, src/sql/azure/hosting/dab/Dockerfile
- Sampled source files: src/cosmosdb/Customer_Success_Agent/app.py, src/cosmosdb/Customer_Success_Agent/backend/app.py, src/horizondb/zava-designer-agent-ui-demo/server.js, src/cosmosdb/Customer_Success_Agent/backend/memory_service.py
- Git tree state: captured
- Evidence fingerprint: 3c6ea1b35492d2d53f5f9127842f0b5c132aeea1602bb7696fe970855ced5cbf

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
