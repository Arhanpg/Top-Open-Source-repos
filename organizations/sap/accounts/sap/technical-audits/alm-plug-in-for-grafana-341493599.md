# SAP/alm-plug-in-for-grafana

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/alm-plug-in-for-grafana
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-07T16:13:08+00:00

## Project purpose

Latest release

## Why this project is used

Extend your analytics for application life-cycle management with the datasource plugins for SAP Cloud ALM and SAP Focused Run.  With the SAP Cloud ALM Plugin for Rest interface, you are able to connect your SAP Cloud ALM tenants and get data in Table format or Time-series format to get new insights on your different ALM processes.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript, Dockerfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @babel/core, @emotion/css, @grafana/data, @grafana/e2e, @grafana/e2e-selectors, @grafana/eslint-config, @grafana/i18n, @grafana/plugin-meta-extractor, @grafana/runtime, @grafana/schema, @grafana/tsconfig, @grafana/ui, @stylistic/eslint-plugin-ts, @swc/core, @swc/helpers, @swc/jest, @testing-library/jest-dom, @testing-library/react, @types/jest, @types/lodash, @types/node, @types/react, @types/react-dom, @types/react-router-dom, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, copy-webpack-plugin, css-loader, eslint, eslint-config-prettier, eslint-plugin-jsdoc, eslint-plugin-react, eslint-plugin-react-hooks, eslint-webpack-plugin, fork-ts-checker-webpack-plugin, glob, identity-obj-proxy, imports-loader, jest, jest-environment-jsdom, prettier, react, react-dom, replace-in-file-webpack-plugin, sass, sass-loader, style-loader, swc-loader, terser-webpack-plugin, ts-node, tsconfig-paths, tslib, typescript, webpack, webpack-cli, webpack-livereload-plugin, webpack-subresource-integrity, webpack-virtual-modules
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: sap-alm-dp-api-datasource/src/ConfigEditor.tsx, sap-alm-dp-api-datasource/src/DataSource.ts, sap-alm-dp-api-datasource/src/format.ts, sap-alm-dp-api-datasource/src/module.ts

## Setup and usage

- Getting Started: 1. Install the data source plugin in your Grafana instance (see Package Assembly).
- Getting Started: 2. Configure your SAP Cloud ALM or SAP Focused RUN connection (see Setup).
- Getting Started: 3. Start building dashboards using the Query Configuration guide.

## Limitations and caveats

- Compatibility: - **Grafana** >= 12.0 (built against Grafana 12.x APIs)
- Compatibility: - **SAP Cloud ALM** Analytics API
- Compatibility: - **SAP Focused RUN** 3.0 FP01 (Beta) and higher

## Evidence and provenance

- README: https://github.com/SAP/alm-plug-in-for-grafana/blob/main/README.md
- README SHA: 2a2766fb760e0045e24fc9238a4738df078e9757
- Manifests: sap-alm-dp-api-datasource/Dockerfile, sap-alm-dp-api-datasource/package.json, sap-alm-dp-api-datasource/.config/Dockerfile
- Sampled source files: sap-alm-dp-api-datasource/src/ConfigEditor.tsx, sap-alm-dp-api-datasource/src/DataSource.ts, sap-alm-dp-api-datasource/src/format.ts, sap-alm-dp-api-datasource/src/module.ts
- Git tree state: captured
- Evidence fingerprint: c65e5bd149db1ae708bbd2895d2289ac01b2c549e3b86f4f0ee4c96c8e35ccf1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
