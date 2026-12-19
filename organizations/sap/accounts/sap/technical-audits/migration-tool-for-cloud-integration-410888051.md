# SAP/migration-tool-for-cloud-integration

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/migration-tool-for-cloud-integration
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:29:50+00:00

## Project purpose

This tool aims to assist SAP customers using SAP Cloud Integration on Neo datacenters who wish to upgrade to SAP Integration Suite on Multi-Cloud datacenters.

## Why this project is used

Tool to migrate your Cloud Integration content from Neo to Cloud Foundry.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, CAP CDS, HTML, CSS, JavaScript, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @cap-js/cds-typer, @cap-js/cds-types, @cap-js/hana, @cap-js/postgres, @cap-js/sqlite, @eslint/js, @sap-cloud-sdk/http-client, @sap/cds, @sap/cds-dk, @sap/xssec, @sapui5/types, @types/node, @types/qs, @types/xml2js, @types/yauzl, @types/yazl, @ui5/cli, @ui5/linter, axios, eslint, globals, mbt, qs, rimraf, tsx, typescript, typescript-eslint, ui5-task-zipper, ui5-tooling-transpile, xml2js, yauzl, yazl
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: srv/server.ts, app/contentviewer/webapp/Component.ts, app/contentviewer/webapp/ext/progressDialog.controller.ts, app/migrationjobs/webapp/Component.ts

## Setup and usage

- Download & Installation: This tool is designed to run locally on your own laptop, server or VM. It is developed using the SAP Cloud Application Programming Model, using Node.js as server language. It can also be hosted on SAP Business Technology Platform natively via CF, HC and Work Zone, or via Docker.
- Download & Installation: Locally stored data is kept in a local SQLite database file.

## Limitations and caveats

- Known Issues: None so far, but please also refer to FAQ and Limitations

## Evidence and provenance

- README: https://github.com/SAP/migration-tool-for-cloud-integration/blob/main/README.md
- README SHA: a6838c3565c48d6d0ab47df128f31c6aa1111465
- Manifests: Dockerfile, package.json, app/contentviewer/package.json, app/migrationjobs/package.json, app/migrationtasks/package.json, app/registration/package.json
- Sampled source files: srv/server.ts, app/contentviewer/webapp/Component.ts, app/contentviewer/webapp/ext/progressDialog.controller.ts, app/migrationjobs/webapp/Component.ts
- Git tree state: captured
- Evidence fingerprint: 45484a7200833a7fbf3b29117e2f4aff1eca184caf07c0557705d6de6cfe763a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
