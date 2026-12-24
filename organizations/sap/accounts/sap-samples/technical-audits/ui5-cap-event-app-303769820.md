# SAP-samples/ui5-cap-event-app

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/ui5-cap-event-app
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:42:18+00:00

## Project purpose

Showcase of two UI5 user interfaces, one built with freestyle SAPUI5 (or rather OpenUI5), the other using SAP Fiori elements, with a CAP backend, using OData V4 with Draft mode.

## Why this project is used

Showcase of SAP Cloud Application Programming Model and OData V4 with draft mode in a freestyle SAPUI5 app and an SAP Fiori elements app.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, HTML, CAP CDS
- Frameworks/libraries: Unknown / not established
- Dependency names: @cap-js/sqlite, @sap/cds, @sap/cds-dk, @ui5/cli, cds-plugin-ui5, cpy-cli, express, lockfile-lint, mkdirp, passport, rimraf, ui5-cap-event-app-server, ui5-cap-event-app-ui-admin, ui5-cap-event-app-ui-form, ui5-middleware-cap, ui5-middleware-livereload
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: packages/server/server.js, packages/server/srv/eventregistration-service.js, packages/ui-admin/webapp/Component.js, packages/ui-form/webapp/Component.js

## Setup and usage

- Download and Installation: 1. Clone the project.
- Download and Installation: git clone https://github.com/SAP-samples/ui5-cap-event-app
- Download and Installation: 2. Use npm to install the dependencies.

## Limitations and caveats

- Limitations: The local database uses in-memory mode. Data will be re-initialized after each restart.
- Limitations: The sample does not cover deployment of the app, where additional considerations e.g. regarding database and authentication are needed.

## Evidence and provenance

- README: https://github.com/SAP-samples/ui5-cap-event-app/blob/main/README.md
- README SHA: f5a56dd32fa804fedbf9dcb8804e9a66b868b026
- Manifests: package.json, packages/server/package.json, packages/ui-admin/package.json, packages/ui-form/package.json
- Sampled source files: packages/server/server.js, packages/server/srv/eventregistration-service.js, packages/ui-admin/webapp/Component.js, packages/ui-form/webapp/Component.js
- Git tree state: captured
- Evidence fingerprint: 62d44cc5161c77cb009bc901b3f0c4a6c2c6849758230b4faae179e404cf45f7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
