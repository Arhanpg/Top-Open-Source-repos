# SAP-samples/s4hana-avc-ui-extension-template

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/s4hana-avc-ui-extension-template
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T23:49:41+00:00

## Project purpose

This repository contains code samples that illustrate how to write a VC UI Extension. It also includes a mock runtime to test VC UI Extensions locally without having the need to build and deploy an archive.

## Why this project is used

The repository contains code samples that illustrate how to write a variant configuration UI extension. It also includes a mock runtime to test VC UI extensions locally without having the need to build and deploy an archive.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, HTML, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: @sap/ux-ui5-tooling, @ui5/cli
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: doc/api/scripts/linenumber.js, doc/api/scripts/prettify/lang-css.js, doc/api/scripts/prettify/prettify.js, webapp/Component.js

## Setup and usage

- Download and Installation: > As mentioned in the Requirements section, the following must be installed:
- Download and Installation: > - Node JS Active LTS (v16)
- Download and Installation: > - UI5 CLI Tools - Global installation happens with the following command: npm install --global @ui5/cli
- Download and Installation: The project is initialized by running the command npm install to resolve the given npm dependencies. It consists of two sample views ( webapp/view/robot_reach.view.xml and webapp/view/robot_commonData.view.xml ) that illustrate how to use the **StandardCharacteristic** and **CustomCharacteristic**. The views make use of mockdata stored in the mockd

## Limitations and caveats

- Limitations: The generic Event Handlers of the sap.i2d.lo.lib.vchclf.api.valuation.controller.CustomCharacteristicGroupBase controller can be applied to most of the UI5 Control events. However there may be situations in which none of the generic handlers can be applied properly. In these cases an own event handler implementation becomes necessary. This can be d

## Evidence and provenance

- README: https://github.com/SAP-samples/s4hana-avc-ui-extension-template/blob/main/README.md
- README SHA: 8489905e74a44bfc78733c474d365ced13dbb2d8
- Manifests: package.json
- Sampled source files: doc/api/scripts/linenumber.js, doc/api/scripts/prettify/lang-css.js, doc/api/scripts/prettify/prettify.js, webapp/Component.js
- Git tree state: captured
- Evidence fingerprint: 4cb023990388ac83c70ab1b01f83f569cdb6fc98fa62e9fff0b09230564ca0f0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
