# SAP-samples/e-mobility-driver-app

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/e-mobility-driver-app
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T03:10:24+00:00

## Project purpose

A comprehensive SAP CAP-based application for e-mobility charging station management, built with TypeScript, Vue.js, and modern development tools.

## Why this project is used

Mobile application (PWA) for drivers of electric vehicles in the context of SAP E-Mobility.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Vue, JavaScript, HTML, CAP CDS, Clean, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: @cap-js/cds-test, @cap-js/cds-typer, @cap-js/cds-types, @cap-js/sqlite, @faker-js/faker, @pinia/testing, @sap-cloud-sdk/connectivity, @sap-cloud-sdk/http-client, @sap-cloud-sdk/resilience, @sap/ams, @sap/ams-dev, @sap/approuter, @sap/cds, @sap/cds-compiler, @sap/cds-dk, @sap/xssec, @testing-library/vue, @types/fs-extra, @types/inquirer, @types/jest, @types/jsdom, @types/leaflet, @types/leaflet.markercluster, @types/lru-cache, @types/node, @types/pdfkit, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @ui5/webcomponents, @ui5/webcomponents-base, @ui5/webcomponents-fiori, @ui5/webcomponents-icons, @ui5/webcomponents-icons-business-suite, @ui5/webcomponents-icons-tnt, @ui5/webcomponents-localization, @ui5/webcomponents-theming, @vite-pwa/assets-generator, @vitejs/plugin-vue, @vitest/coverage-v8, @vue/tsconfig, @vueuse/core, canvas, chalk, commander, cross-fetch, eslint, eslint-config-prettier, eslint-plugin-import-x, eslint-plugin-prettier, eslint-plugin-vue, express, fs-extra, globals, happy-dom, inquirer, jest, jest-junit, jsdom, leaflet, leaflet.markercluster, lru-cache, odata-query, pdfkit, pinia, prettier, qr-code-styling, ts-jest, tsx, typescript, vite, vite-plugin-pwa, vitest, vue, vue-cookies, vue-eslint-parser, vue-i18n, vue-router, vue-tsc
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: app/driver-vue/src/i18n/index.ts, app/driver-vue/src/router/index.ts, app/driver-vue/src/store/badges/index.ts, app/driver-vue/src/store/evse/index.ts

## Setup and usage

- Installation scripts: npm run install:all # Install all dependencies (CLI-based)

## Limitations and caveats

- 🔐 Security & Authentication: - **Production**: SAP IAS (Identity Authentication Service)
- 🔐 Security & Authentication: - **Development**: Custom mock authentication via CLI profiles
- 🔐 Security & Authentication: - **Authorization**: Role-based access control with badges
- 🔐 Security & Authentication: - **AMS Integration**: Authorization Management Service for policies

## Evidence and provenance

- README: https://github.com/SAP-samples/e-mobility-driver-app/blob/main/README.md
- README SHA: 17413d6dbdf00381610ea2baf545e2a7f061e27b
- Manifests: package.json, approuter/package.json, cli/package.json, app/driver-vue/package.json
- Sampled source files: app/driver-vue/src/i18n/index.ts, app/driver-vue/src/router/index.ts, app/driver-vue/src/store/badges/index.ts, app/driver-vue/src/store/evse/index.ts
- Git tree state: captured
- Evidence fingerprint: 3db3b51d5a13039cc16cee50912ef2d2b4c34caaef51aa7ce99fcc952d1e8628

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
