# microsoft/Build26-DEM364-simplify-app-dev-with-cloud-native-postgresql-in-azure-horizondb

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/Build26-DEM364-simplify-app-dev-with-cloud-native-postgresql-in-azure-horizondb
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T10:00:41+00:00

## Project purpose

Build the **Zava Designer Agent** — an AI-powered room designer that analyzes a photo of your living room and recommends furniture from a 100K-product catalog — using nothing but **Azure HorizonDB** (Azure's cloud-native PostgreSQL service).

## Why this project is used

Demo of the Zava Designer Agent — an AI room designer using Azure HorizonDB for vector search, graph traversal, multimodal embeddings, and reranking all inside one Postgres database. From Microsoft Build 2026.

## Core features

- Chunk and embed 100K products with two lines of SQL. The on_change trigger auto-processes new inserts.: Chunk and embed 100K products with two lines of SQL. The on_change trigger auto-processes new inserts.
  - Evidence: README.md#✨ Key HorizonDB Features Demonstrated
- BM25 full-text + DiskANN vector + RRF fusion + semantic reranking — all in a single function call, filtered by category.: BM25 full-text + DiskANN vector + RRF fusion + semantic reranking — all in a single function call, filtered by category.
  - Evidence: README.md#✨ Key HorizonDB Features Demonstrated
- **Upcoming feature (Summer 2026):** the native ai.search() function is on the HorizonDB roadmap and ships in **Summer 2026**. Until then, this demo provides the: **Upcoming feature (Summer 2026):** the native ai.search() function is on the HorizonDB roadmap and ships in **Summer 2026**. Until then, this demo provides the same capability through equivalent helper functions (public.search / public.search_orig) defined in ai-search.sql.
  - Evidence: README.md#✨ Key HorizonDB Features Demonstrated
- AI-extracted style tags (ai.extract) build a property graph: (:Product)-[:HAS_STYLE]->(:Style)-[:SIMILAR_TO]->(:Style). Cypher queries discover cross-category, : AI-extracted style tags (ai.extract) build a property graph: (:Product)-[:HAS_STYLE]->(:Style)-[:SIMILAR_TO]->(:Style). Cypher queries discover cross-category, cross-style recommendations.
  - Evidence: README.md#✨ Key HorizonDB Features Demonstrated
- Call LLMs and rerankers directly from SQL — no external service orchestration needed.: Call LLMs and rerankers directly from SQL — no external service orchestration needed.
  - Evidence: README.md#✨ Key HorizonDB Features Demonstrated

## Technology stack

- Languages: JavaScript, CSS, PLpgSQL, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @vitejs/plugin-react, concurrently, cors, dotenv, express, pg, react, react-dom, vite
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/zava-designer-agent-ui-demo/server.js, src/zava-designer-agent-ui-demo/src/App.jsx, src/zava-designer-agent-ui-demo/src/components/AgentTrace.jsx, src/zava-designer-agent-ui-demo/src/components/ChatBubble.jsx

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/Build26-DEM364-simplify-app-dev-with-cloud-native-postgresql-in-azure-horizondb/blob/main/README.md
- README SHA: 93ca39038f74c3b620a3c3f0b8a75959a8c24e07
- Manifests: src/zava-designer-agent-ui-demo/package.json
- Sampled source files: src/zava-designer-agent-ui-demo/server.js, src/zava-designer-agent-ui-demo/src/App.jsx, src/zava-designer-agent-ui-demo/src/components/AgentTrace.jsx, src/zava-designer-agent-ui-demo/src/components/ChatBubble.jsx
- Git tree state: captured
- Evidence fingerprint: e586d01c46948096e00396d9844fec4546001f57804aedb94fa32f4a53c4b491

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
