# SAP-samples/hana-developer-cli-tool-example

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/hana-developer-cli-tool-example
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T01:43:42+00:00

## Project purpose

> **Version 4.x introduces significant changes including Express 5 migration, refactored database connection handling, and major performance improvements. While we've tested extensively, please be aware of potential issues in your specific environment.**

## Why this project is used

Learn how to build a developer-centric SAP HANA command line tool, particularly designed to be used when performing SAP HANA development in non-SAP tooling (for example from VS Code).

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, TypeScript, Vue, Dockerfile, HTML, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @agentmarkup/vite, @cap-js-community/odata-v2-adapter, @cap-js/graphql, @cap-js/hana, @cap-js/postgres, @cap-js/sqlite, @cap-js/telemetry, @inquirer/prompts, @json2csv/node, @modelcontextprotocol/sdk, @sap-cloud-sdk/resilience, @sap/cds, @sap/cds-common-content, @sap/cds-dk, @sap/cds-fiori, @sap/eslint-plugin-cds, @sap/textbundle, @sap/xsenv, @types/express, @types/mocha, @types/node, @types/vscode, @types/yargs, @vscode/test-electron, @vscode/vsce, @wdio/cli, @wdio/globals, @wdio/local-runner, @wdio/mocha-framework, @wdio/spec-reporter, body-parser, c8, cds-swagger-ui-express, chai, chai-as-promised, chalk, check-node-version, chromedriver, cli-cursor, cli-highlight, cross-env, csv-parse, debug, didyoumean2, dotenv, esbuild, eslint, esmock, exceljs, express, figures, glob, hdb, inquirer, js-convert-case, js-yaml, jszip, latest-version, marked, marked-terminal, mermaid, mocha, mochawesome, mock-fs, multer, odata2openapi, open, ora, properties, rxjs, sap-hdb-promisfied, sinon, stringify-changelog, supertest, swagger-jsdoc, swagger-ui-express, terminal-kit, typescript, update-notifier, uuid, vitepress, vitepress-plugin-mermaid, vue, wdio-ui5-service, webdriverio, ws, yargs
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: mcp-server/src/index.ts, bin/index.js, index.js, routes/index.js

## Setup and usage

- Requirements / Download and Installation: If you would rather just access the tool directly, it is now available in npm as well. You can install via:
- Requirements / Download and Installation: npm install -g hana-cli
- Installation Methods: A["SAP HANA CLI Tool"] --> B{Installation Method}
- Installation Methods: B --> B1["NPM Package Quick Install"]
- Installation Methods: B1 --> B1a["npm install -g hana-cli"]
- Installation Methods: B1a --> B1b["✅ Ready to Use"]
- Installation Methods: B --> B2["Clone & Build From Source"]
- Installation Methods: B2 --> B2a["Clone Repository from GitHub"]

## Limitations and caveats

- Security: This application primarily uses the default-env.json that is often used in local development for connectivity to a remote HANA DB (although it can of course be used with a local SAP HANA, express edition instance as well). For more details on how the default-env.json works, see the readme.md of the @sap/xsenv package or the @sap/hdi-deploy package.
- Cross-Platform Support: The HANA CLI tool is designed to work seamlessly across Windows, Linux, and macOS platforms. This section describes the cross-platform features and testing strategies employed to ensure consistent behavior.
- Platform Compatibility: The tool has been tested and validated on:
- Platform Compatibility: - **Windows**: Windows 10 and later
- Platform Compatibility: - **Linux**: Ubuntu, Debian, RHEL, and other major distributions
- Platform Compatibility: - **macOS**: macOS 10.15 (Catalina) and later
- Cross-Platform Testing: The project includes comprehensive cross-platform testing:
- Run cross-platform specific tests: npm run test:platform

## Evidence and provenance

- README: https://github.com/SAP-samples/hana-developer-cli-tool-example/blob/main/README.md
- README SHA: 8da2201fee3824fdb4f0c018df7918ca74674365
- Manifests: package.json, .devcontainer/Dockerfile, agent-instructions/package.json, docs/package.json, mcp-server/package.json, vscode-extension/package.json
- Sampled source files: mcp-server/src/index.ts, bin/index.js, index.js, routes/index.js
- Git tree state: captured
- Evidence fingerprint: e3a1258a554bc58f9266b028ed89b7758ff754756ce542fa033ad768e3dba254

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
