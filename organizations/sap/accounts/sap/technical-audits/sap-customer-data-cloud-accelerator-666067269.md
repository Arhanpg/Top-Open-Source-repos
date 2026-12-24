# SAP/sap-customer-data-cloud-accelerator

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/sap-customer-data-cloud-accelerator
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:26:10+00:00

## Project purpose

The SAP Customer Data Cloud accelerator is local development environment for SAP Customer Data Cloud.

## Why this project is used

The SAP Customer Data Cloud accelerator is a local development environment for SAP CDC. Enables the use of all modern tools, including modern JavaScript and real source control. Provides code separation, enabling best practices, unit tests and quality checks

## Core features

- Web SDK: WebSdk (Example Code): Web SDK: WebSdk (Example Code)
  - Evidence: README.md#Feature Configuration
- Web ScreenSets: WebScreenSets (Example Code): Web ScreenSets: WebScreenSets (Example Code)
  - Evidence: README.md#Feature Configuration
- E-mail Templates: EmailTemplates (Example Code): E-mail Templates: EmailTemplates (Example Code)
  - Evidence: README.md#Feature Configuration
- SMS Templates: SmsTemplates (Example Code): SMS Templates: SmsTemplates (Example Code)
  - Evidence: README.md#Feature Configuration
- Policies: Policies (Example Code): Policies: Policies (Example Code)
  - Evidence: README.md#Feature Configuration
- Schema: Schema (Example Code): Schema: Schema (Example Code)
  - Evidence: README.md#Feature Configuration
- Permission Groups: PermissionGroups (Example Code): Permission Groups: PermissionGroups (Example Code)
  - Evidence: README.md#Feature Configuration

## Technology stack

- Languages: JavaScript, HTML, SCSS, Less, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: @babel/cli, @babel/core, @babel/preset-env, @sap_oss/automated-usage-tracking-tool, axios, babel-cli, babel-plugin-transform-import-meta, babel-preset-env, commander, cross-env, cypress, cypress-iframe, cypress-real-events, cypress-wait-until, dotenv, jest, jest-environment-jsdom, jest-location-mock, jszip, light-server, mustache, prettier, start-server-and-test
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cdc-accelerator/core/index.js, cdc-accelerator/core/__tests__/accelerator.common.test.js, cdc-accelerator/core/__tests__/accelerator.test.js, cdc-accelerator/core/__tests__/cli.test.js

## Setup and usage

- Getting Started: To get started it is necessary to have **git** and **node.js** installed on the local machine.
- 2.2 AOA Usage Tracking Credentials: The accelerator automatically reports usage to the Automation Operations & Analytics (AOA) platform after each successful deploy. To enable this, add your AOA credentials to the .env file:
- 2.2 AOA Usage Tracking Credentials: AOA_CLIENT_ID="your_aoa_client_id"
- 2.2 AOA Usage Tracking Credentials: AOA_CLIENT_SECRET="your_aoa_client_secret"
- 2.2 AOA Usage Tracking Credentials: Credentials can be requested by contacting a tool contribuitor. If these variables are not set, tracking is silently skipped and the deploy is unaffected.
- 2.2 AOA Usage Tracking Credentials: > Optionally, AOA_TOKEN_URL and AOA_API_URL can be set to override the default production endpoints (e.g. for testing).

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP/sap-customer-data-cloud-accelerator/blob/main/README.md
- README SHA: a7a567914d79cd0453757ea38fb293f140128c3f
- Manifests: package.json
- Sampled source files: cdc-accelerator/core/index.js, cdc-accelerator/core/__tests__/accelerator.common.test.js, cdc-accelerator/core/__tests__/accelerator.test.js, cdc-accelerator/core/__tests__/cli.test.js
- Git tree state: captured
- Evidence fingerprint: 3a0faf93bb2f6ebce366faa9696d1d25943ee954ebfa4d780a5c76f8b1d1587d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
