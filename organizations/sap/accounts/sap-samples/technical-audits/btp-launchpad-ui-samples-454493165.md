# SAP-samples/btp-launchpad-ui-samples

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/btp-launchpad-ui-samples
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T02:10:39+00:00

## Project purpose

This repository contains the sample projects which are discussed in blog Designing UI5 Apps for SAP Launchpad Service – Part 1.

## Why this project is used

Sample code of UI projects for SAP BTP Launchpad Service.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @sap/ux-ui5-tooling, mbt, npm-run-all, rimraf
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: btp-samples-consumed-service/service/index.js, btp-samples-cdm-multiple-apps/lib/src/comp/reuse/Component.js, btp-samples-cdm-multiple-apps/lib/src/comp/reuse/controller/Main.controller.js, btp-samples-cdm-multiple-apps/lib/src/controls/Reuse.js

## Setup and usage

- Download and Installation: To deploy the consumed sample service (required for split destination scenario):
- Download and Installation: - Go to the btp-samples-consumed-service directory
- Download and Installation: - cf create-service-broker btp-samples-consumed-service brokerUser business_service_broker_password https://btp-samples-consumed-service-broker.cfapps. .hana.ondemand.com --space-scoped
- Download and Installation: To deploy one of the samples to your space:
- Download and Installation: - Go to a samples directory
- Download and Installation: - If the mta.yaml file contains a placeholder {YOURDOMAIN}, replace it with the subdomain of the subaccount where you deploy to
- Download and Installation: - Subscribe the Launchpad service to your sub account
- Download and Installation: - Go to Launchpad configuration -> Content Providers and sync the HTML5 Apps provider

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP-samples/btp-launchpad-ui-samples/blob/main/README.md
- README SHA: 2e14b3a32509572eec5728a3c930a43c9bcc5898
- Manifests: package.json, btp-samples-cdm-multiple-apps/package.json, btp-samples-cdm-simple-app/package.json, btp-samples-consumed-service/package.json, btp-samples-multiple-apps/package.json, btp-samples-simple-app/package.json
- Sampled source files: btp-samples-consumed-service/service/index.js, btp-samples-cdm-multiple-apps/lib/src/comp/reuse/Component.js, btp-samples-cdm-multiple-apps/lib/src/comp/reuse/controller/Main.controller.js, btp-samples-cdm-multiple-apps/lib/src/controls/Reuse.js
- Git tree state: captured
- Evidence fingerprint: 179554e274c1fbaf66ca5f44463dbdc8b8b0747c2f77481b12701fc336250ab1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
