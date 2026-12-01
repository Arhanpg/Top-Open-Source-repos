# SAP-samples/btp-cap-genai-rag

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/btp-cap-genai-rag
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T23:29:04+00:00

## Project purpose

Welcome to our dedicated GitHub repository, designed to provide valuable support to developers, partners and customers aiming to create advanced **GenAI** solutions on **SAP Business Technology Platform (SAP BTP)** following the **Reference Architecture**. Inside, you'll find a carefully crafted example that follows SAP BTP's respected Golden Path development approach. Discover how to smoothly integrate different **Foundation Models** and **Large Language Models (LLMs)** via **Generative AI Hub** by SAP AI Core, make the most of LangChain in CAP and use advanced techniques like output parsing according a custom schema or **Retrieval Augmented Generation (RAG)** through embeddings and **SAP HANA Cloud's Vector Engine** to achieve even higher value for your use case.

## Why this project is used

Explore this repository for GenAI samples on SAP Business Technology Platform (SAP BTP). We provide examples for single and multitenant versions, showcasing integration of LLMs via SAP AI Core, LangChain in SAP CAP, and advanced techniques like Retrieval Augmented Generation (RAG).

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, HCL, HTML, CAP CDS, JavaScript, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @cap-js/cds-typer, @cap-js/cds-types, @cap-js/hana, @cap-js/sqlite, @langchain/community, @langchain/core, @sap-ai-sdk/ai-api, @sap-ai-sdk/langchain, @sap-cloud-sdk/connectivity, @sap-cloud-sdk/http-client, @sap-cloud-sdk/openapi, @sap/approuter, @sap/cds, @sap/cds-dk, @sap/hana-client, @sap/hdi-deploy, @sap/html5-app-deployer, @sap/xsenv, @sapui5/types, @types/express, @types/node, @types/sap__xsenv, @ui5/cli, @wdio/spec-reporter, ai, cross-env, eslint, express, langchain, npm-run-all, prettier, tsx, typescript, ui5-middleware-livereload, ui5-middleware-simpleproxy, ui5-task-zipper, ui5-tooling-transpile, wdio-qunit-service, zod
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: router/index.js, app/ui/webapp/Component.ts, app/ui/webapp/controller/App.controller.ts, app/ui/webapp/controller/BaseController.ts

## Setup and usage

- Getting started: This sample scenario comes with a step-by-step tutorial for a deployment in your own SAP BTP landscape. Check the following chapters and setup the scenario step-by-step in your own environment. The guide covers the deployment of the single-tenant as well as the multitenant version of the application.
- Getting started: 1. Scenario Introduction
- Getting started: 3. Scenario Deployment
- Getting started: 4. Application Testing
- Getting started: 5. Extend the solution

## Limitations and caveats

- Known Issues, Open Tasks and Additional Details: - **Error during paketo build process**
- Known Issues, Open Tasks and Additional Details: - Description: The **cap-js/sqlite** package is currently not part of the dependencies as it causes issues during the paketo build process.
- Known Issues, Open Tasks and Additional Details: - Workaround: Install the **cap-js/sqlite** package manually without saving it in your package dependencies by running - **npm i @cap-js/sqlite --no-save** in the _/(multi/single)-tenant/code_ directory.

## Evidence and provenance

- README: https://github.com/SAP-samples/btp-cap-genai-rag/blob/main/README.md
- README SHA: a2db759649dd3fb80eb34402a3ccbbdbdffdfb72
- Manifests: package.json, db/package.json, router/Dockerfile, router/package.json, app/html5-deployer/package.json, app/ui/package.json
- Sampled source files: router/index.js, app/ui/webapp/Component.ts, app/ui/webapp/controller/App.controller.ts, app/ui/webapp/controller/BaseController.ts
- Git tree state: captured
- Evidence fingerprint: f2410b34979f47d50c855320268f3797f1dd1d6d0beb72576196bf2642995445

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
