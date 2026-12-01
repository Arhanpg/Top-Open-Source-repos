# SAP-samples/btp-ai-core-consumption-monitor

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/btp-ai-core-consumption-monitor
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T23:12:29+00:00

## Project purpose

> **Disclaimer:** This tool is provided as-is and is not covered by SAP Support. This is not a replacement of the official billing documents you receive from SAP. The information provided by this tool is purely indicative. SAP does not guarantee the accuracy of the data displayed.

## Why this project is used

BTP AI Core Consumption Monitor and Fin Ops

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, CAP CDS, HTML, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: @cap-js/hana, @cap-js/sqlite, @eslint/js, @sap/cds, @sap/cds-dk, @sap/hana-client, @sap/xsenv, @sap/xssec, @types/react, @types/react-dom, @vitejs/plugin-react, autoprefixer, eslint, express, lucide-react, nodemailer, passport, postcss, react, react-dom, react-router-dom, recharts, tailwindcss, vite
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: app/dashboard/src/components/index.js, srv/server.js, app/dashboard/build-zip.js, app/dashboard/Component.js

## Setup and usage

No setup information established.

## Limitations and caveats

- Security – Roles & Authorization: The application defines two role templates in xs-security.json:
- Security – Roles & Authorization: | Role Collection | Role Template | Access |
- Security – Roles & Authorization: |----------------|---------------|--------|
- Security – Roles & Authorization: | AICore_FinOps_Admin | Admin | Full access — manage configuration, trigger checks, view all data, manage notifications |
- Security – Roles & Authorization: | AICore_FinOps_Viewer | Viewer | Read-only — view dashboards, monthly data, and alert history |
- Security – Roles & Authorization: Role-based authorization is enforced via @requires annotations in srv/service.cds. Assign the role collections to users or user groups in the BTP Cockpit after deployment.
- Security – Roles & Authorization: > In local development (cds watch), a dummy auth provider is used — all users are treated as Admin. In production ([production] profile in package.json), XSUAA is enforced.
- Known Issues: - Token data (input/output) is only available for GenAI models (GPT, Claude, etc.) — vector_storage and retrieval_text show "—" for tokens

## Evidence and provenance

- README: https://github.com/SAP-samples/btp-ai-core-consumption-monitor/blob/main/README.md
- README SHA: 42a8a4682631dfb38494d59b16458cd7febd7409
- Manifests: package.json, app/dashboard/package.json
- Sampled source files: app/dashboard/src/components/index.js, srv/server.js, app/dashboard/build-zip.js, app/dashboard/Component.js
- Git tree state: captured
- Evidence fingerprint: 4ec51d18d30541aeb6d0f0cf35d2611ded749ed6d98486ab95bb771861b6c7c7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
