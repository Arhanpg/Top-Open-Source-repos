# UI5/webcomponents-geomap

- Company: SAP
- Account: UI5
- Repository: https://github.com/UI5/webcomponents-geomap
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-08T07:43:35+00:00

## Project purpose

Geomap Web Component for visualizing geospatial data based on UI5 Web Components.

## Why this project is used

Geomap Web Component for visualizing geospatial data based on UI5 Web Components.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript, HTML, CSS, MDX
- Frameworks/libraries: Unknown / not established
- Dependency names: @commitlint/cli, @commitlint/config-conventional, @cypress/code-coverage, @docusaurus/core, @docusaurus/module-type-aliases, @docusaurus/preset-classic, @docusaurus/tsconfig, @docusaurus/types, @maplibre/maplibre-gl-style-spec, @mdx-js/react, @semantic-release/changelog, @semantic-release/commit-analyzer, @semantic-release/git, @semantic-release/github, @semantic-release/npm, @semantic-release/release-notes-generator, @types/geojson, @ui5/webcomponents, @ui5/webcomponents-base, @ui5/webcomponents-icons, @ui5/webcomponents-icons-business-suite, @ui5/webcomponents-theming, @ui5/webcomponents-tools, clsx, conventional-changelog-conventionalcommits, cypress, cypress-ct-lit, esbuild, eslint-plugin-cypress, husky, junit-report-merger, lit, maplibre-gl, npm-run-all, playground-elements, prism-react-renderer, raw-loader, react, react-dom, react-splitter-light, rimraf, semantic-release, tarts, terra-draw, terra-draw-maplibre-gl-adapter, typescript, vite-plugin-checker, vite-plugin-istanbul
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: website/src/components/Editor/index.js, website/src/pages/index.js, lib/copy-css.js, lib/copy-worker.js

## Setup and usage

No setup information established.

## Limitations and caveats

- Content Security Policy (CSP) Requirements: This Web Component integrates MapLibre GL JS to provide interactive mapping capabilities.
- Content Security Policy (CSP) Requirements: Since MapLibre internally uses Web Workers and blob: URLs, certain Content Security Policy (CSP) directives must be enabled for the component to function correctly.
- Security / Disclosure: If you find any bug that may be a security problem, please follow our instructions at in our security policy on how to report it. Please do not create GitHub issues for security-related doubts or problems.

## Evidence and provenance

- README: https://github.com/UI5/webcomponents-geomap/blob/main/README.md
- README SHA: fe0b69416404f3d8c0facbf2e5716971450d109b
- Manifests: package.json, website/package.json
- Sampled source files: website/src/components/Editor/index.js, website/src/pages/index.js, lib/copy-css.js, lib/copy-worker.js
- Git tree state: captured
- Evidence fingerprint: db6cada6d4578352e3964104170f8294c29f9be6be25f65bd2b54e52033c9fcb

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
