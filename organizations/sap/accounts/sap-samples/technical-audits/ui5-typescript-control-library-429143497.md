# SAP-samples/ui5-typescript-control-library

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/ui5-typescript-control-library
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:52:42+00:00

## Project purpose

This repository demonstrates and explains how to develop UI5 control libraries in TypeScript.

## Why this project is used

This repository demonstrates how to develop UI5 control libraries in TypeScript.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Less, HTML, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @prettier/plugin-xml, @types/openui5, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @ui5/cli, @ui5/ts-interface-generator, eslint, karma, karma-chrome-launcher, karma-coverage, karma-ui5, karma-ui5-transpile, lockfile-lint, npm-run-all, prettier, prettier-plugin-properties, rimraf, typescript, ui5-middleware-livereload, ui5-tooling-transpile
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/Example.gen.d.ts, src/Example.ts, src/ExampleRenderer.ts, src/library.ts

## Setup and usage

- Installation / Setup: git clone https://github.com/SAP-samples/ui5-typescript-control-library.git
- Installation / Setup: cd ui5-typescript-control-library
- Installation / Setup: npm ci installs exactly the dependency versions (and integrity hashes) pinned in the committed package-lock.json. Use npm install only when you intend to change dependencies, and commit the updated lockfile.
- Usage: Start the control sample page:
- Usage: This opens the example control sample page in a browser window which triggers several things at once whenever any code is changed:
- Usage: * A re-generation of the TypeScript interfaces for the controls (so TypeScript knows all the generated control methods)
- Usage: * A reload of the page displayed in the browser (and implicit transpilation of TypeScript to JavaScript code)
- Usage: This is the mode in which you can best develop the controls within this library when doing changes to the control metadata or creating new controls.

## Limitations and caveats

- Known Issues: There are limitations, including:
- Known Issues: * The project uses private APIs in the testing area, e.g. resources/sap/ui/test/starter/createSuite.js. This is because the underlying template does so and only some of the private API usages have been removed so far.

## Evidence and provenance

- README: https://github.com/SAP-samples/ui5-typescript-control-library/blob/main/README.md
- README SHA: c3d0fdf080c4bbed27f409256223d457315cf967
- Manifests: package.json
- Sampled source files: src/Example.gen.d.ts, src/Example.ts, src/ExampleRenderer.ts, src/library.ts
- Git tree state: captured
- Evidence fingerprint: 4eab8a481478977233532bd420ecb2abf131b27342f56efd6ad2f5b0185ea240

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
