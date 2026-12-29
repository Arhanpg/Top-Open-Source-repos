# SAP/feature-toggle-node

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/feature-toggle-node
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-29T10:08:29+00:00

## Project purpose

A Node.js module for enabling or disabling Node.js-based SAP Business Application Studio features.

## Why this project is used

A Node.js module for enabling or disabling Node.js-based SAP Business Application Studio features.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @commitlint/cli, @commitlint/config-conventional, @istanbuljs/nyc-config-typescript, @types/chai, @types/mocha, @types/node, @types/rimraf, @types/sinon, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, chai, coveralls, cz-conventional-changelog, eslint, eslint-config-prettier, eslint-plugin-prettier, husky, mocha, node-cache, npm-run-all, nyc, prettier, rimraf, sinon, source-map-support, ts-node, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/api.ts, src/cache.ts, src/client.ts, src/current_context.ts

## Setup and usage

- Download and Installation: Install the feature-toggle-node as a dependency.
- Download and Installation: 1. Import the extension into your SAP Business Application Studio.
- Download and Installation: 2. Open the command prompt at the root of your extension.
- Download and Installation: 3. Add the feature-toggle-node to the dependency section of your 'package.json' file by entering the following in the command prompt:
- Download and Installation: $ npm install @sap-devx/feature-toggle-node --save
- Usage: Use the feature-toggle-node as follows:
- Usage: import { isFeatureEnabled } from "@sap-devx/feature-toggle-node";
- Usage: if (await isFeatureEnabled("EXTENSION_NAME", "FEATURE_TOGGLE_NAME")) {

## Limitations and caveats

- Security Considerations: - **Feature toggles are not an access-control mechanism.** Targeting (users, tenants, subaccounts, workspaces, landscapes) is evaluated client-side from environment variables of the running process. Anyone who controls the process environment can change the result. Never use isFeatureEnabled to protect data or authorize actions; enforce those check
- Security Considerations: - The default endpoint uses plain HTTP inside the Kubernetes cluster; transport encryption there is expected to come from the service mesh (Istio mTLS). When the server is reached outside the mesh, set FTM_HOST to an https:// URL. A warning is logged when plain HTTP is used for a non-cluster host.
- Security Considerations: - The feature toggle server API is unauthenticated and returns the full toggle catalog, including targeting lists. Restrict access to it on the server/network side (mesh authorization policy, network policy).

## Evidence and provenance

- README: https://github.com/SAP/feature-toggle-node/blob/master/README.md
- README SHA: dd7326a4665f78947a9fbda2794d40287ade5b1b
- Manifests: package.json
- Sampled source files: src/api.ts, src/cache.ts, src/client.ts, src/current_context.ts
- Git tree state: captured
- Evidence fingerprint: 03d5c3636c2870e1a2f0915431e5cbbe91301f156bc4de0babd3e7c5a7c16b7c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
