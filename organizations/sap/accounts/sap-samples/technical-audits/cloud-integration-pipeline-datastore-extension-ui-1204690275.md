# SAP-samples/cloud-integration-pipeline-datastore-extension-ui

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/cloud-integration-pipeline-datastore-extension-ui
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T19:22:52+00:00

## Project purpose

This is a CAP/SAP Fiori Elements application for managing datastore entries. The application uses the Process Integration Pipeline Extension - Restart via Data Store package.

## Why this project is used

The UI provides a simplified and user-friendly approach to accessing on-demand APIs from the datastore extension package for error handling, resending, moving and cancelling messages.

## Core features

- **Multi-Tenant Support**: Switch between multiple SAP Cloud Integration environments (DEV, RTE, Pre-Prod, etc.) without redeployment using the "Select Tenant" b: **Multi-Tenant Support**: Switch between multiple SAP Cloud Integration environments (DEV, RTE, Pre-Prod, etc.) without redeployment using the "Select Tenant" button
  - Evidence: README.md#Features
- **Datastore Overview**: View all **global** datastores with message counts and overdue message indicators: **Datastore Overview**: View all **global** datastores with message counts and overdue message indicators
  - Evidence: README.md#Features
- **Datastore Entry Overview**: View all messages of a datastore and their properties (Scenario ID, Processing Stage, Receiver, Number of Restarts, etc.): **Datastore Entry Overview**: View all messages of a datastore and their properties (Scenario ID, Processing Stage, Receiver, Number of Restarts, etc.)
  - Evidence: README.md#Features
- **Filtering**: Filter datastores and entries by various criteria: **Filtering**: Filter datastores and entries by various criteria
  - Evidence: README.md#Features
- **Bulk Operations**: Apply operations to multiple selected entries or all filtered entries at once: **Bulk Operations**: Apply operations to multiple selected entries or all filtered entries at once
  - Evidence: README.md#Features
- **Restart**: Retry failed message processing: **Restart**: Retry failed message processing
  - Evidence: README.md#Features
- **Delete**: Permanently remove message: **Delete**: Permanently remove message
  - Evidence: README.md#Features
- **Move to No-Retry datastore**: Move entries to a No-Retry datastore: **Move to No-Retry datastore**: Move entries to a No-Retry datastore
  - Evidence: README.md#Features
- **Move to Datastore**: Move entries to any target datastore: **Move to Datastore**: Move entries to any target datastore
  - Evidence: README.md#Features
- **Error Analysis**: Inspect error messages, HTTP response headers, and metadata per message: **Error Analysis**: Inspect error messages, HTTP response headers, and metadata per message
  - Evidence: README.md#Features
- **Payload Decoding**: Decode base64-encoded message payloads on demand: **Payload Decoding**: Decode base64-encoded message payloads on demand
  - Evidence: README.md#Features
- **Detail Page Actions**: Restart, delete, and move actions directly on the detail page of each message: **Detail Page Actions**: Restart, delete, and move actions directly on the detail page of each message
  - Evidence: README.md#Features

## Technology stack

- Languages: JavaScript, CAP CDS, HTML, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: @cap-js/cds-types, @cap-js/sqlite, @sap-cloud-sdk/http-client, @sap/cds, @sap/cds-dk, @sap/ux-ui5-tooling, @sap/xssec, @ui5/cli, dotenv, express, mbt, rimraf, ui5-task-zipper
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: app/datastores-ui/webapp/Component.js, app/datastores-ui/webapp/ext/ControllerExt.js, app/datastores-ui/webapp/ext/CustomActions.js, srv/service.js

## Setup and usage

- Quick Start (local): 1. **Clone the repository**
- Quick Start (local): git clone https://github.com/SAP-samples/cloud-integration-pipeline-datastore-extension-ui.git
- Quick Start (local): cd cloud-integration-pipeline-datastore-extension-ui
- Quick Start (local): 2. **Install dependencies**
- Quick Start (local): 3. **Configure credentials**
- Quick Start (local): Edit .env and set TENANTS_CONFIG to a JSON array with your OAuth credentials and API endpoint for each tenant. See CONFIGURATION.md for the exact format and where to find the credentials.
- Quick Start (local): > **Important**: The TENANTS_CONFIG value must be on a single line in the .env file.
- Quick Start (local): 4. **Start the application**

## Limitations and caveats

- Known Issues: - Filter operators starts with, ends with, and not equal to are not supported for datastore entries. Supported operators are: contains, equal to, and between.
- Known Issues: - Closing the filter banner does not refresh the data in the datastore entries table, in this case you need to refresh the page to reset the table (alternatively, remove the filters in the filter menu instead of closing the banner in the first place)

## Evidence and provenance

- README: https://github.com/SAP-samples/cloud-integration-pipeline-datastore-extension-ui/blob/main/README.md
- README SHA: 9acf8fadb26cbc893e123ae17b8acd28db6f959b
- Manifests: package.json, app/datastores-ui/package.json
- Sampled source files: app/datastores-ui/webapp/Component.js, app/datastores-ui/webapp/ext/ControllerExt.js, app/datastores-ui/webapp/ext/CustomActions.js, srv/service.js
- Git tree state: captured
- Evidence fingerprint: 61970d56a75efbd99677d74aab6616082ed7e8106d22d65736d48b4579918cb4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
