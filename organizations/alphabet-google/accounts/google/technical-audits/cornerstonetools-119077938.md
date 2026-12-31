# google/cornerstoneTools

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/cornerstoneTools
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T10:03:53+00:00

## Project purpose

cornerstoneTools ================

## Why this project is used

A framework for tools built on top of Cornerstone.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: babel-core, babel-loader, babel-preset-env, chai, cornerstone-core, cornerstone-math, coveralls, docdash, eslint, eslint-loader, eslint-plugin-import, gitbook-plugin-edit-link, gitbook-plugin-github, hammerjs, istanbul, istanbul-instrumenter-loader, jsdoc, karma, karma-chrome-launcher, karma-coverage, karma-firefox-launcher, karma-mocha, karma-phantomjs-launcher, karma-webpack, lodash, mocha, opn-cli, phantomjs-prebuilt, shx, webpack
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.js, src/orientation/index.js, src/referenceLines/index.js, config/webpack/index.js

## Setup and usage

- Usage: See the live examples and wiki for documentation (Soon to be replaced by tools.cornerstonejs.org) on how to use this library
- Usage: **A common setup when using modules:**
- Usage: import Hammer from 'hammerjs'; // npm install --save hammerjs
- Usage: import * as cornerstone from 'cornerstone-core'; // npm install --save cornerstone-core
- Usage: import * as cornerstoneTools from 'cornerstone-tools';
- Usage: // Specify external dependencies
- Usage: cornerstoneTools.external.cornerstone = cornerstone;
- Usage: cornerstoneTools.external.Hammer = Hammer;

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/cornerstoneTools/blob/master/README.md
- README SHA: ff5a51ec74d3489961c942c83c1a0dcab7689009
- Manifests: package.json
- Sampled source files: src/index.js, src/orientation/index.js, src/referenceLines/index.js, config/webpack/index.js
- Git tree state: captured
- Evidence fingerprint: b8aba3b475599232a16561e0276447e26633e14000e5f0dd16c724f39099b1f8

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
